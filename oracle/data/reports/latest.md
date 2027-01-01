# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2027-01-01T07:28:54+00:00

- predictions written: **48926**
- resolved and scored: **38777**
- annulled: **172** (rate 0.4% — OK)

- observed event rate: **0.1368**
- Brier (forecaster): 0.119370
- Brier (baseline):   0.119370
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0965** (mean group 359.02)
- **n_eff 1090.5 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 37603 (n_eff 1088.4), Brier 0.114872, paired d +0.00012127 — indistinguishable from baseline
- `liq_band_v1`: n 37305 (n_eff 1070.8), Brier 0.114528, paired d -0.00006732 — indistinguishable from baseline
- `liqtier_v1`: n 37603 (n_eff 1088.4), Brier 0.115152, paired d -0.00015940 — indistinguishable from baseline
- `momo_v1`: n 37603 (n_eff 1088.4), Brier 0.115112, paired d -0.00011926 — indistinguishable from baseline
- `momo_v2`: n 37305 (n_eff 1070.8), Brier 0.115320, paired d -0.00085898 — indistinguishable from baseline
- `ownrate_v1`: n 37603 (n_eff 1088.4), Brier 0.120731, paired d -0.00573817 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
