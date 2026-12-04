# IEEE SPC 2015 Standard Competition Protocol (`ieee_spc_standard/`)

Reference reproduction workspace for the IEEE Signal Processing Cup (SPC) 2015 standard 12-train / 11-test partition reported in Main Table III.

## Contents
- `WFPV_OVD_PISC.m`, `trans_prob.m`, `moving.m`: Reference protocol scripts (`ksrc=train` restricts empirical transition priors strictly to the 12 training recordings `DATA_01..DATA_12`; `Results/` stores per-recording `.mat` outputs).
- `results_v1_summary.txt`: Summary MAE rows (`ksrc=trainall`: `train=0.7756`, `test=2.1637`, `all=1.4395`; archived LOO row: `train=0.8744`, `test=2.1833`, `all=1.5004`).
- `results_v1_per_record.txt`, `results_v1_full_log.txt`: Per-recording AAE logs.

## Usage
```matlab
cd ieee_spc_standard
WFPV_OVD_PISC
```
