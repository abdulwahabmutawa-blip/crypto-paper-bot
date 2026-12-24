# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-24T06:35:13+00:00

- predictions written: **46268**
- resolved and scored: **36003**
- annulled: **132** (rate 0.4% — OK)

- observed event rate: **0.1410**
- Brier (forecaster): 0.122453
- Brier (baseline):   0.122453
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0995** (mean group 360.0)
- **n_eff 980.8 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 34829 (n_eff 970.8), Brier 0.117649, paired d +0.00018191 — indistinguishable from baseline
- `liq_band_v1`: n 34531 (n_eff 953.3), Brier 0.117343, paired d -0.00006166 — indistinguishable from baseline
- `liqtier_v1`: n 34829 (n_eff 970.8), Brier 0.118037, paired d -0.00020541 — indistinguishable from baseline
- `momo_v1`: n 34829 (n_eff 970.8), Brier 0.118005, paired d -0.00017385 — indistinguishable from baseline
- `momo_v2`: n 34531 (n_eff 953.3), Brier 0.117856, paired d -0.00057485 — indistinguishable from baseline
- `ownrate_v1`: n 34829 (n_eff 970.8), Brier 0.123897, paired d -0.00606521 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
