# DS-PIT: A Dual-Scale Tracking Framework for Robust PPG-based Heart Rate Estimation in Daily Life and Exercise

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![MATLAB](https://img.shields.io/badge/MATLAB-R2021a%2B-orange.svg)](https://www.mathworks.com/)
[![Python](https://img.shields.io/badge/Python-3.8%2B-green.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/MCU-STM32F103%20Cortex--M3-red.svg)](embedded_cortex_m3/)

Official open-source implementation, experimental drivers, statistical analyzers, embedded ARM Cortex-M3 firmware, and full reproducibility suite for the **IEEE Journal of Biomedical and Health Informatics (JBHI)** manuscript:

> **A Dual-Scale Tracking Framework for Robust PPG-based Heart Rate Estimation in Daily Life and Exercise**  
> *Manuscript ID: JBHI-01577-2026*

---

## 1. Overview & Architecture

Wrist-worn photoplethysmography (PPG) heart rate (HR) monitoring in daily life and intensive physical exercise suffers from severe non-stationary motion artifacts (MAs) that frequently overlap with the cardiac fundamental band and induce abrupt harmonic jumps or spectral lock-in.

**DS-PIT (Dual-Scale Prior-Informed Tracking)** addresses this challenge via a training-free, two-stage architecture:
1. **Stage 1 — Two-Branch Amplitude-Ratio Spectral Enhancement**:
   - Processes 8-s sliding windows (2-s shift, `25 Hz` working rate, $N_{\text{FFT}}=1024$ zero-padded FFT) of pre-filtered PPG and tri-axial accelerometer signals.
   - Applies a two-branch amplitude-ratio enhancer ($L_{\text{WF}}=15$) fusing historical-PPG and tri-axial ACC reference spectral suppression via normalized ratio weighting.
   - Linearly interpolates the enhanced spectrum onto $K=161$ discrete HR states ($40\text{--}200\text{ BPM}$, $1\text{-BPM}$ resolution).
2. **Stage 2 — Dual-Scale Fixed-Lag Viterbi Tracker**:
   - **Macro-Scale Long-Term Bayesian Prior (LBP)**: Restricts spectral evidence to $[0.75, 3.0]\text{ Hz}$ ($45\text{--}180\text{ BPM}$) with a symmetric $30\text{-BPM}$ linear edge taper and modulates observation temperature $\tau_t \in [0.7, 1.3]$ using the deviation $d_t$ from a causal 15-frame (30-s) running anchor $\mathcal{B}_t$ ($\tau_t=1$ during the initial 15-frame warmup) smoothed by a 30-frame (60-s) reliability EMA.
   - **Micro-Scale Short-Term Spectral Constraint (SSC)**: Enforces beat-to-beat continuity via a zero-drift Gaussian transition kernel ($\sigma_{\text{SSC}}=2\text{ BPM}$), decoded by a banded fixed-lag Viterbi smoother ($W_{\text{band}}=13, D=3$, 4-s decoder lookahead) followed by a **centered 3-point median filter** (6.4-s total algorithmic lookahead including 0.4-s resampling group delay; 14.4-s nominal initial wait).

---

## 2. Headline Experimental Results

All results below are 100% reproducible via the scripts and pre-computed logs included in this repository:

### A. Controlled Treadmill & Exercise Benchmark (IEEE SPC 2015, 23 Recordings)
Under the standard IEEE Signal Processing Cup (SPC) 2015 competition partition protocol (`ieee_spc_standard/`):
| Split | Recordings | Subject-Macro MAE $\pm$ SD (BPM) | Median MAE (BPM) |
|:---|:---:|:---:|:---:|
| **12-Recording Training Set** | S01–S12 | **0.78 $\pm$ 0.44** | 0.72 |
| **10-Recording Test Set** (rec. 14–23, excl. #13 `DATA_S04_T01`) | 10 Test | **2.10 $\pm$ 1.96** | 1.31 |
| **Full 11-Recording Test Set** | 11 Test | **2.16 $\pm$ 1.87** | 1.56 |
| **All 23 Recordings Combined (12/11)** | All 23 | **1.44 $\pm$ 1.48** | 1.00 |
| **All 23 Recordings (LOO-23 Ablation)** | All 23 | **1.50 $\pm$ 1.54** | 1.00 |

*Note:* The 12-Train (`0.78`) and 11-Test (`2.16`) competition rows correspond to the `ksrc=trainall` partition (`1.44 ± 1.48` weighted macro across all 23 recordings in `results_v1_summary.txt`), whereas `1.50 ± 1.54` is the LOO-23 ablation macro average in Main Table III Note `e` and Section III-C.

### B. Unconstrained Multi-Hour Daily-Life Generalization (Unified Zero-Retuning Configuration)
Evaluated across **87,130 valid evaluation windows** (87,175 reference-valid windows across 30 subjects; 108,172 2-s blocks, `60.10 h` total) using a single frozen, training-free parameter set (`matlab/a2_cfg.m`, no subject-specific tuning or ground-truth transition training):
| Dataset | Subjects / Windows | Subject-Macro MAE $\pm$ SD (BPM) | Median (IQR) MAE (BPM) | Subject-Macro RMSE (BPM) | Coverage |
|:---|:---:|:---:|:---:|:---:|:---:|
| **PPG-DaLiA** | 15 subjects / 64,697 windows (64,652 valid) | **5.83 $\pm$ 2.18** | **5.23 (2.61)** | 11.11 | 99.93% |
| **WESAD** | 15 subjects / 22,478 windows | **5.76 $\pm$ 3.24** | **4.97 (4.27)** | 9.86 | 100.00% |
| **IEEE SPC (Zero-Retuning)** | 23 recordings / 3,203 windows | **6.77 $\pm$ 9.22** | **3.77 (2.64)** | 10.28 | 97.81% |

### C. Real-Hardware Embedded MCU Profiling (STM32F103, 72-MHz ARM Cortex-M3, No FPU)
We separate **three explicit embedded measurement scopes** (SWD SRAM replay; live optical/IMU drivers, wireless radio, and direct hardware energy metering excluded, with energy derived solely from STM32F103 datasheet typical current projections):

| Implementation Scope | Directory | Pooled Latency (2-s Hop) | Duty Factor | Algo Static RAM / Stack | Flash (Algo / Total FW) | Scope & Full-Cohort Parity |
|:---|:---|:---:|:---:|:---:|:---:|:---|
| **R1 Standalone Raw Kernel ($\tau_t=1$)** | `embedded_cortex_m3/` | **5.887 ms** (dense 65.74 ms) | 0.29% (kernel only) | 3.2 kB RAM / 256 B stack (7.59 kB SRAM w/ test harness: 4,116 B `.data` + 3,220 B `.bss` + 256 B stack) | $\approx$4.7 kB code | Stage-2 banded Viterbi ($W=13$) on offline obs. only (`S1–S4`, `S6`, $\tau_t$ excl.); `254/254` exact |
| **R2 Full End-to-End DSP (`float32` `-O2`)** | `embedded_e2e_float32/` | **208.44 ms** (P95 224.01 ms; DaLiA 223.71 / WESAD 185.52) | 10.42% | **26.6 kB** (26,556 B) / 2.2 kB stack (2,192 B) | **21.8 kB** / 22.8 kB | Complete **S1–S6** DSP chain (`float32` soft-float); C99 MAE **5.827 / 5.760 BPM** (30 subj.) |
| **R2 Full End-to-End DSP (`Q31` `-O3`)** | `embedded_e2e_q31_opt/` | **27.06 ms** (**7.70$\times$ speedup**; P95 28.88 ms; 30-subj. MCU **26.64 ms**) | **1.35%** (30-subj. **1.33%**) | **26.4 kB** (26,416 B) / **1.5 kB** stack (1,528 B) | **26.8 kB** / **27.8 kB** | Complete **S1–S6** fixed-point (`Q50/Q31/Q16` + pruned FFT + sym.\ FIR); C99 MAE **5.821 / 5.758 BPM**; **`15,253/15,253 (100%)`** MCU match |

---

## 3. Repository Structure

```text
DS-PIT/
├─ README.md                         # Project overview, quickstart, and paper mapping
├─ REPRODUCIBILITY_GUIDE.md          # Step-by-step dataset setup & full reproduction guide
├─ LICENSE                           # MIT License
├─ run_all_experiments.m             # Master MATLAB entry point (live verification & full re-run)
│
├─ matlab/                           # Core DS-PIT MATLAB implementation & experiment drivers
│  ├─ ds5.m                          # Core DS-PIT tracker & ablation engine
│  ├─ a2_cfg.m                       # Frozen unified parameter configuration (Table II)
│  ├─ prep_dump2.m / prep_ieee.m     # Dataset preprocessing & spectral cache builders
│  ├─ prep_winlen.m                  # Window-length sensitivity cache builder (4s, 6s, 8s)
│  ├─ build_dalia_act.m              # PPG-DaLiA activity label alignment helper
│  ├─ exp_table1_stats.m             # Main Table I & Supp Table S5 dataset & HR statistics
│  ├─ exp_a2_core.m                  # Main Table III & Supp Table S6 headline cross-dataset metrics
│  ├─ exp_a2_fig_boxplot.m           # Main Fig. 6 four-arm factorial ablation (Baseline, +SSC, +LBP, Full)
│  ├─ exp_a2_fig_traj_arms.m         # Main Fig. 5 representative trajectory comparisons (DaLiA S5)
│  ├─ exp_a2_fig_sens.m              # Main Fig. 7 sensitivity to sigma_SSC and fixed lag D
│  ├─ exp_a2_tables.m                # Supp Tables S2, S7, S8 & Section II-C/III-D ablations
│  ├─ exp_a2_extra.m                 # Supp Tables S1, S12 (3-axis ACC & activity-stratified MAE)
│  ├─ exp_a2_nestedcv.m              # Supp Table S9 Leave-One-Subject-Out nested cross-validation
│  ├─ exp_ieee_prior_split.m         # Supp Section S1 2x2 transition-prior vs. support factorial
│  ├─ exp_lbp_temp_t3.m              # Supp Section S1 / Table S4 dynamic temperature tau_t contrast
│  ├─ exp_a2_heatmap.m               # Supp Sec. S2 / Main Fig. 8 activity-by-HR error heatmap
│  └─ results/                       # Pre-computed .mat outputs, execution logs, and CSV tables
│
├─ ieee_spc_standard/                # Standard IEEE SPC 2015 competition protocol (Main Table III)
│  ├─ WFPV_OVD_PISC.m                # Standard partition protocol driver
│  ├─ trans_prob.m / moving.m        # Empirical transition matrix & 4-point centered moving average
│  ├─ results_v1_summary.txt         # Summary MAE across 12-Train, 10-Test, 11-Test, and All-23
│  └─ Results/                       # Saved per-recording predictions (Result_1.mat .. Result_23.mat)
│
├─ supplementary_controls/           # Isolated supplementary control experiments
│  ├─ ieee25_control/                # Supp Section S5 / Table S16: 25-Hz vs. 125-Hz sampling rate control
│  └─ pv_factorial/                  # Supp Section S4 & Tables S14-S15: Phase Vocoder 2x2 factorial
│
├─ embedded_cortex_m3/               # R1 standalone tau_t=1 raw Viterbi kernel (5.89 ms, 3.2 kB RAM)
│  ├─ fw/                            # Bare-metal C99 kernel (main.c, startup.c, stm32f103.ld, Makefile)
│  ├─ check_results.py               # Binary capture verifier & cycle/latency statistics
│  ├─ energy_estimate.py             # Datasheet-bounded energy & average power calculator
│  ├─ analyze_matrix.py              # Multi-clock (24/48/72 MHz) & multi-bandwidth (W=7/13/25) analyzer
│  └─ results/                       # Hardware SWD RAM dumps (fw_results.bin, matrix/*.bin) & summaries
│
├─ embedded_e2e_float32/             # R2 complete S1-S6 end-to-end DSP in C99 float32 (208.44 ms, 26.6 kB RAM)
│  ├─ src/                           # Modular C99 stages (fe_filter, fe_resample, spec, enhance, lbp, decode, smooth)
│  ├─ fw/                            # STM32F103 bare-metal mailbox firmware (fw.elf, fw.bin, fw.map)
│  ├─ host_test/ & host_driver/      # Double/float32 parity verifier & OpenOCD SWD replay driver
│  └─ results/                       # STM32F103 SWD captures & results_summary_e2e.json
│
├─ embedded_e2e_q31_opt/             # R2 optimized S1-S6 fixed-point Q31 (27.06 ms, 7.70x) & f32-opt + M4F static
│  ├─ src_q31_opt/ & src_f32_opt/    # Fixed-point Q50/Q31/Q16 and pruned float32 C99 DSP pipelines
│  ├─ fw/                            # STM32F103/M4F firmware images (fw_q31_opt.elf, fw_f32_opt.elf, fw_m4f.elf)
│  ├─ host_test/ & host_driver/      # Full 30-subject C99 parity harness + enriched 30-subj/4.25-h MCU runner
│  └─ results/                       # results_summary_e2e_opt.json, full30_host_eval.json, mcu_q31_enriched/
│
├─ scripts/                          # Python statistical analyzers & automated paper verifier
│  ├─ verify_paper_results.py        # 53-point automated consistency check (MATLAB + R2 embedded E2E)
│  ├─ analyze_predictions.py         # Nonparametric bootstrap CI, exact sign-flip, and Holm-Bonferroni CLI
│  └─ four_arm_stats.py              # Four-arm factorial paired contrast & Monte Carlo analyzer
│
├─ tests/                            # Automated Python unit & reproducibility test suite (18 tests)
└─ figures/                          # Vector PDF figures & TikZ/PGFPlots LaTeX sources
```

---

## 4. Quickstart Verification (Under 5 Seconds)

### A. Verify All 53 Paper & Supplementary Metrics via Python (No MATLAB Required)
Run the automated consistency verifier and unit test suite using standard Python 3 (zero third-party dependencies required):

```bash
python scripts/verify_paper_results.py
python -m unittest discover -s tests -v
```

- `scripts/verify_paper_results.py` checks **53 headline metrics** across Main Tables I–IV, Main Figs. 5–8, Main Sections III-B through III-F, Supplementary Sections S1–S7 (Tables S1–S18), and the STM32F103 end-to-end `float32`/`Q31` + 30-subject hardware captures against the saved experimental outputs (`53 passed, 0 failed`).
- `unittest discover` runs **18 unit and reproducibility tests** verifying the exact sign-flip permutation engine, Holm-Bonferroni step-down correction, cluster bootstrap confidence intervals, and paper-to-log numerical identity.

### B. Live MATLAB Reproduction
In MATLAB (R2021a or later), run from the repository root:

```matlab
run_all_experiments('verify')        % Verifies IEEE SPC Table III + runs ds5.m live on cache2/
run_all_experiments('recompute_all') % Re-executes all experiment drivers and regenerates logs/figures
```

---

## 5. Paper Table & Figure $\leftrightarrow$ Script Mapping

| Paper / Supplement Target | Description | Driver Script | Output Log / Artifact |
|:---|:---|:---|:---|
| **Main Table I & Supp Table S5** | Dataset characteristics & HR distribution ($<60$ / $>180$ BPM share in Table S5) | `matlab/exp_table1_stats.m` | `matlab/results/table1_stats_log.txt` |
| **Main Table II** | Unified frozen hyperparameter table | `matlab/a2_cfg.m` | `matlab/a2_cfg.m` |
| **Main Table III & Sec. III-B.1** | IEEE SPC 2015 standard competition benchmark ($0.78 / 2.10 / 2.16$ BPM; 12/11 `1.44`, LOO-23 `1.50`) | `ieee_spc_standard/WFPV_OVD_PISC.m` | `ieee_spc_standard/results_v1_summary.txt` |
| **Main Table III & Sec. III-B.1** | Unified generalization on PPG-DaLiA ($5.83 \pm 2.18$) & WESAD ($5.76 \pm 3.24$) | `matlab/exp_a2_core.m` | `matlab/results/a2_core_log.txt` |
| **Main Fig. 6, Sec. III-C & Supp Table S13** | Four-arm factorial ablation (Baseline, +SSC, +LBP, Full DS-PIT) | `matlab/exp_a2_fig_boxplot.m`, `scripts/four_arm_stats.py` | `matlab/results/a2_fig_boxplot_macro_lbp_log.txt` |
| **Main Fig. 5 & Sec. III-C** | Representative HR tracking trajectory (PPG-DaLiA Subject S5) | `matlab/exp_a2_fig_traj_arms.m` | `matlab/results/a2_fig_traj_arms_log.txt` |
| **Main Fig. 7 & Sec. III-D** | Sensitivity to transition bandwidth $\sigma_{\text{SSC}}$ & smoother lag $D$ | `matlab/exp_a2_fig_sens.m` | `matlab/results/a2_tables_log.txt` |
| **Main Table IV, Sec. III-B.2 & Supp Table S11** | STM32F103 R1 standalone $\tau_t=1$ raw Viterbi decoder profiling | `embedded_cortex_m3/check_results.py` | `embedded_cortex_m3/results/mcu_check_summary.txt` |
| **Main Table IV, Sec. III-B.2 & Supp Table S17** | R2 complete S1–S6 STM32F103 profiling (`float32` 208.4 ms vs. `Q31` 27.1 ms, 7.70x) | `embedded_e2e_float32/analyze_e2e.py`, `embedded_e2e_q31_opt/analyze_e2e_opt.py` | `embedded_e2e_*/results/results_summary_e2e*.json` |
| **Supp Sec. S7 & Table S18** | Full 30-subject host C99 parity (`5.82/5.76 BPM`) & STM32F103 30-subj/4.25-h runs | `embedded_e2e_q31_opt/host_test/eval_full30.py`, `analyze_q31_enriched.py` | `full30_host_eval.json`, `results_summary_q31_enriched.json` |
| **Supp Sec. S5 & Table S16** | Isolated 25-Hz vs. 125-Hz sampling rate control on IEEE SPC | `supplementary_controls/ieee25_control/run_ieee25_isolated.m` | `supplementary_controls/ieee25_control/results.json` |
| **Supp Sec. S6** | Earlier window-length sensitivity ($4, 6, 8\text{ s}$) on PPG-DaLiA & WESAD | `matlab/prep_winlen.m`, `matlab/exp_winlen_cmp.m` | `matlab/results/winlen_log.txt`, `winlen.mat` |
| **Supp Sec. S1 & Table S3** | Transition prior / acceptance-gate checks on IEEE SPC, DaLiA & WESAD | `matlab/exp_ieee_prior_split.m` | `matlab/results/ieee_prior_split_log.txt` |
| **Supp Sec. S1 & Table S4** | Dynamic temperature $\tau_t$ contrast & exploratory families | `matlab/exp_lbp_temp_t3.m` | `matlab/results/lbp_temp_t3_log.txt`, `SUPPLEMENTARY_STATISTICS_20261007.csv` |
| **Supp Table S9** | Leave-One-Subject-Out (LOSO) nested cross-validation ($12 \times 15$ grid) | `matlab/exp_a2_nestedcv.m` | `matlab/results/a2_nestedcv_log.txt` |
| **Supp Table S7** | Causal fixed-lag latency sweep ($D \in \{1,2,3,4,6,10,15\}$) & causal smoothers | `matlab/exp_a2_tables.m`, `exp_a2_causal_smooth.m` | `matlab/results/a2_tables_log.txt` |
| **Supp Sec. S4 & Tables S14--S15** | Phase Vocoder $2 \times 2$ factorial (frozen legacy control) | `supplementary_controls/pv_factorial/` | `supplementary_controls/pv_factorial/` |
| **Supp Table S1** | Tri-axial accelerometer reference channel ablation ($x, y, z, \text{PC1}, \text{sum}$) | `matlab/exp_a2_extra.m` | `matlab/results/a2_extra_log.txt` |
| **Main Fig. 8 & Supp Table S12** | Activity-stratified & HR-band / motion-quartile error breakdown | `matlab/exp_a2_extra.m`, `exp_a2_core.m` | `matlab/results/a2_extra_log.txt`, `a2_core_log.txt` |

---

## 6. Dataset Setup (For Rebuilding Spectral Caches from Raw Signals)

Pre-computed results and logs are already included in `matlab/results/`, `ieee_spc_standard/Results/`, `supplementary_controls/`, and `embedded_cortex_m3/results/`. To rebuild the spectral cache (`matlab/cache2/`) from raw public datasets, download the three public benchmarks and set the `DSPIT_DATA_ROOT` environment variable (or place them under `./raw_data/`):

1. **IEEE Signal Processing Cup (SPC) 2015** ([IEEE DataPort / Zhilin Zhang](https://zenodo.org/record/3902710)):
   - Place `Training_data/` (`DATA_01_TYPE01.mat` … `DATA_12_TYPE02.mat`) and `Test_data/` (`TEST_S01_T01.mat` … `TEST_S08_T01.mat`, `True_S01_T01.mat` … `True_S08_T01.mat`) under `<DSPIT_DATA_ROOT>/ieee_spc/`.
2. **PPG-DaLiA** ([UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/495/ppg+dalia)):
   - Place extracted subject MAT/pkl files under `<DSPIT_DATA_ROOT>/PPG-DaLiA/S1/` … `S15/`.
3. **WESAD** ([UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/465/wesad+wearable+stress+and+affect+detection)):
   - Place extracted subject files under `<DSPIT_DATA_ROOT>/WESAD/S2/` … `S17/`.

Then in MATLAB:
```matlab
setenv('DSPIT_DATA_ROOT', '/path/to/your/datasets');
cd matlab
prep_ieee      % Generates cache2/ieee_S1..S23.mat
prep_dump2     % Generates cache2/dalia_S1..S15.mat and cache2/wesad_S1..S15.mat
```

See [REPRODUCIBILITY_GUIDE.md](REPRODUCIBILITY_GUIDE.md) for detailed step-by-step instructions.

---

## 7. Citation

If you find this repository or the DS-PIT framework useful in your research, please cite:

```bibtex
@article{ma2026dspit,
  author  = {Ma, Xiao and Meng, Danqi and Hu, Rui and Meng, Xiuyuan and Yang, Jianfeng},
  title   = {A Dual-Scale Tracking Framework for Robust PPG-based Heart Rate Estimation in Daily Life and Exercise},
  journal = {IEEE Journal of Biomedical and Health Informatics},
  year    = {2026},
  note    = {Manuscript JBHI-01577-2026 (under minor revision)}
}
```

---

## 8. License

This project is released under the [MIT License](LICENSE).
