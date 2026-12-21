# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-21T06:04:28+00:00

- predictions written: **45262**
- resolved and scored: **34929**
- annulled: **129** (rate 0.4% — OK)

- observed event rate: **0.1422**
- Brier (forecaster): 0.123361
- Brier (baseline):   0.123361
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1014** (mean group 360.06)
- **n_eff 933.3 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 33755 (n_eff 920.3), Brier 0.118403, paired d +0.00022064 — indistinguishable from baseline
- `liq_band_v1`: n 33457 (n_eff 903.0), Brier 0.118124, paired d -0.00006141 — indistinguishable from baseline
- `liqtier_v1`: n 33755 (n_eff 920.3), Brier 0.118836, paired d -0.00021235 — indistinguishable from baseline
- `momo_v1`: n 33755 (n_eff 920.3), Brier 0.118820, paired d -0.00019630 — indistinguishable from baseline
- `momo_v2`: n 33457 (n_eff 903.0), Brier 0.118538, paired d -0.00047530 — indistinguishable from baseline
- `ownrate_v1`: n 33755 (n_eff 920.3), Brier 0.124785, paired d -0.00616127 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
