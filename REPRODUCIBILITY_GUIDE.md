# DS-PIT Reproducibility Guide

This document provides step-by-step instructions to reproduce every table, figure, statistical test, and hardware profiling result reported in **JBHI-01577-2026** (*A Dual-Scale Tracking Framework for Robust PPG-based Heart Rate Estimation in Daily Life and Exercise*) and its **Supplementary Materials (Sections S1–S7)**, including the end-to-end STM32F103 C99 pipelines (`embedded_e2e_float32/` and `embedded_e2e_q31_opt/`).

---

## 1. Three Levels of Reproducibility

To support fast verification as well as full end-to-end recomputation, this repository supports three reproducibility tiers:

| Tier | Requirements | Execution Time | What It Verifies |
|:---|:---|:---:|:---|
| **Tier 1: Instant Log & Artifact Audit** | Python $\ge 3.8$ (standard library only) | $< 2\text{ s}$ | Verifies 53 headline numbers across Main & Supplement (incl.\ E2E `float32` / `Q31` & 30-subj.\ parity) + 18 unit tests (`scripts/verify_paper_results.py`). |
| **Tier 2: Live Tracker & Statistical Evaluation** | MATLAB R2021a+ & Spectral Cache (`cache2/`) | $\sim 15\text{ s}$ | Executes `ds5.m` with `a2_cfg.m` across all 53 recordings/subjects (90,378 windows) and regenerates all tables/figures (`run_all_experiments.m`). |
| **Tier 3: Full Raw-Signal Preprocessing & Hardware Build** | Raw Public Datasets + `arm-none-eabi-gcc` | $\sim 10\text{ min}$ | Rebuilds `cache2/` from raw PPG/ACC/ECG waveforms (`prep_ieee.m`, `prep_dump2.m`) and compiles the bare-metal STM32F103 firmware (`embedded_cortex_m3/fw/Makefile`). |

---

## 2. Tier 1: Automated Python Consistency & Statistical Test Suite

From the repository root, run:

```bash
python scripts/verify_paper_results.py
python -m unittest discover -s tests -v
```

### Statistical Analysis CLI (`scripts/analyze_predictions.py`)
The Python post-processing engine implements:
- Subject-macro and window-pooled MAE, RMSE, Median, IQR, P95, Bland–Altman Bias and 95% Limits of Agreement ($\text{Bias} \pm 1.96\,\text{SD}$), and Pearson $r$.
- Subject-level nonparametric percentile bootstrap 95% confidence intervals ($B=10{,}000$ resamples, deterministic `--seed`).
- Exact two-sided paired sign-flip permutation test ($2^N$ exhaustive enumeration for $N=15$ subjects; exact resolution $2^{-14} = 6.10 \times 10^{-5}$) with Holm–Bonferroni step-down multiplicity adjustment.

Example invocation for the four-arm factorial ablation contrasts (Main Fig. 6 & Supp Table S13; requires exported `a2_fig_boxplot.json` vectors from MATLAB):
```bash
python scripts/four_arm_stats.py --input <a2_fig_boxplot_vectors.json> --output-dir <empty_output_dir> --seed 20260930
```

---

## 3. Tier 2: MATLAB Tracker & Ablation Suite

### A. Frozen Unified Configuration (`matlab/a2_cfg.m`)
All multi-hour daily-life experiments (PPG-DaLiA and WESAD) and unified zero-retuning transfers use the exact configuration returned by `a2_cfg()`:

```matlab
o.f_lo        = 40;       % Lower state grid bound (BPM)
o.f_hi        = 200;      % Upper state grid bound (BPM), K = 161 states
o.step        = 1;        % Grid spacing (1 BPM)
o.D           = 3;        % Fixed-lag Viterbi lookahead (3 windows = 4 s wait)
o.state_lo_hz = 0.75;     % Macro-scale LBP lower frequency bound (45 BPM)
o.state_hi_hz = 3.0;      % Macro-scale LBP upper frequency bound (180 BPM)
o.edge_taper  = 30;       % Symmetric linear edge taper width (30 BPM)
o.smooth_mode = 'median'; % Post-decoding smoother type
o.smooth_m    = 3;        % Centered 3-point median filter
o.sigma       = 2;        % Micro-scale SSC transition standard deviation (2 BPM)
o.obs_mode    = 'ratio';  % Two-branch amplitude-ratio spectral score
o.wf_variant  = 'orig';   % Two-branch history-PPG / ACC enhancer (L_WF = 15)
o.lbp_temp_w  = 1;        % Dynamic observation temperature enabled
o.lbp_temp_win= 30;       % Causal reliability EMA horizon L_rel (30 frames = 60 s; anchor buffer N_hist = 15 frames)
o.lbp_temp_lo = 0.7;      % Minimum temperature tau_min
o.lbp_temp_hi = 1.3;      % Maximum temperature tau_max
```

### B. Running Specific Experiment Drivers
In MATLAB:
```matlab
addpath('matlab');

% 1. Main Table I & Supp Table S5: Dataset & HR distribution statistics
run('matlab/exp_table1_stats.m');

% 2. Main Table III & Supp Table S6: Headline cross-dataset generalization
run('matlab/exp_a2_core.m');

% 3. Main Fig. 6 & Section III-C: Four-arm factorial ablation (Baseline, +SSC, +LBP, Full)
run('matlab/exp_a2_fig_boxplot.m');

% 4. Main Fig. 5 & Section III-C: Representative trajectory (PPG-DaLiA S5)
run('matlab/exp_a2_fig_traj_arms.m');

% 5. Main Fig. 7 & Supp Tables S2, S7, S8: Sensitivity & component ablations
run('matlab/exp_a2_fig_sens.m');
run('matlab/exp_a2_tables.m');

% 6. Supp Table S9: Leave-One-Subject-Out (LOSO) nested cross-validation
run('matlab/exp_a2_nestedcv.m');

% 7. Supp Section S1: Transition-prior vs. spectral support checks on IEEE SPC
run('matlab/exp_ieee_prior_split.m');

% 8. Supp Tables S1 & S12: 3-axis ACC reference & activity-stratified MAE
run('matlab/exp_a2_extra.m');
```

### C. IEEE SPC 2015 Standard Competition Protocol (`ieee_spc_standard/`)
To reproduce the standard IEEE SPC 2015 partition results reported in Main Table III (`0.78 ± 0.44 BPM` on 12-Train, `2.10 ± 1.96 BPM` on 10-Test, `2.16 ± 1.87 BPM` on 11-Test, `1.44 ± 1.48 BPM` on 12/11 All-23, `1.50 ± 1.54 BPM` on LOO-23):
```matlab
cd ieee_spc_standard
WFPV_OVD_PISC
```

---

## 4. Tier 3: Embedded ARM Cortex-M3 Firmware & Hardware Profiling (`embedded_cortex_m3/`)

The `embedded_cortex_m3/` directory contains the bare-metal C99 implementation of the DS-PIT Stage-2 MAP tracker profiled on a physical **STM32F103** (72-MHz ARM Cortex-M3, 256-KiB Flash, 64-KiB SRAM, no hardware FPU) via ST-LINK/V2 SWD and the hardware DWT cycle counter (`DWT->CYCCNT`).

### A. Inspect Saved Hardware Captures (No Hardware Required)
```bash
python embedded_cortex_m3/check_results.py
python embedded_cortex_m3/energy_estimate.py
python embedded_cortex_m3/analyze_matrix.py
```

### B. Recompile Bare-Metal Firmware
Requires `arm-none-eabi-gcc` in `PATH`:
```bash
cd embedded_cortex_m3/fw
make clean && make
arm-none-eabi-size fw.elf
```
See [`embedded_cortex_m3/REPRODUCTION.md`](embedded_cortex_m3/REPRODUCTION.md) for OpenOCD flashing and SWD SRAM dump commands.

---

## 5. Tier 3 (Continued): End-to-End C99 `float32` & Fixed-Point `Q31` STM32F103 Pipelines (`embedded_e2e_float32/`, `embedded_e2e_q31_opt/`)

Whereas `embedded_cortex_m3/` isolates only the temperature-disabled ($\tau_t=1$) Viterbi decoding kernel on offline spectral observations (`5.89 ms`, `3.2 kB RAM`), the two end-to-end directories implement all six DS-PIT stages (`S1–S6`) in modular C99:

### A. Cross-Compile Bare-Metal Firmware (`arm-none-eabi-gcc`)
```bash
cd embedded_e2e_float32/fw && make clean && make   # Builds fw.elf (soft-float float32, 208.44 ms/step)
cd ../../embedded_e2e_q31_opt/fw && make clean && make   # Builds fw_q31_opt.elf (27.06 ms/step), fw_f32_opt.elf, fw_m4f.elf
```

### B. Full 30-Subject Host C99 Parity (`gcc` + `DSPIT_DATA_ROOT`)
```bash
cd embedded_e2e_q31_opt/host_test
make && make run_full30
export DSPIT_DATA_ROOT=/path/to/your/datasets
python eval_full30.py
```
This runs the exact STM32F103 C99 sources (`float32`, `float32-opt`, `Q31`) across all 15 PPG-DaLiA and 15 WESAD unsegmented recordings (`87,130` valid windows), verifying subject-macro MAEs of `5.8206` / `5.7583 BPM` vs. MATLAB `5.8302` / `5.7569 BPM`. Notice that SWD replay omits live optical/IMU sensor drivers, wireless radio stacks, and direct hardware power measurement; `fw_m4f.elf` is a static VFP disassembly verification only.
