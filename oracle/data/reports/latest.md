# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-30T07:00:51+00:00

- predictions written: **48262**
- resolved and scored: **38089**
- annulled: **162** (rate 0.4% — OK)

- observed event rate: **0.1379**
- Brier (forecaster): 0.120220
- Brier (baseline):   0.120220
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.097** (mean group 359.31)
- **n_eff 1065.5 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 36915 (n_eff 1061.4), Brier 0.115696, paired d +0.00009292 — indistinguishable from baseline
- `liq_band_v1`: n 36617 (n_eff 1043.8), Brier 0.115317, paired d -0.00006397 — indistinguishable from baseline
- `liqtier_v1`: n 36915 (n_eff 1061.4), Brier 0.115951, paired d -0.00016246 — indistinguishable from baseline
- `momo_v1`: n 36915 (n_eff 1061.4), Brier 0.115918, paired d -0.00012919 — indistinguishable from baseline
- `momo_v2`: n 36617 (n_eff 1043.8), Brier 0.116066, paired d -0.00081225 — indistinguishable from baseline
- `ownrate_v1`: n 36915 (n_eff 1061.4), Brier 0.121659, paired d -0.00586968 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
