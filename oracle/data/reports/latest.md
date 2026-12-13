# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-13T13:50:16+00:00

- predictions written: **42488**
- resolved and scored: **32030**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1478**
- Brier (forecaster): 0.127499
- Brier (baseline):   0.127499
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1042** (mean group 359.85)
- **n_eff 834.3 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 30856 (n_eff 814.1), Brier 0.122300, paired d +0.00017404 — indistinguishable from baseline
- `liq_band_v1`: n 30558 (n_eff 797.0), Brier 0.121942, paired d -0.00004484 — indistinguishable from baseline
- `liqtier_v1`: n 30856 (n_eff 814.1), Brier 0.122613, paired d -0.00013921 — indistinguishable from baseline
- `momo_v1`: n 30856 (n_eff 814.1), Brier 0.122689, paired d -0.00021571 — indistinguishable from baseline
- `momo_v2`: n 30558 (n_eff 797.0), Brier 0.122227, paired d -0.00033000 — indistinguishable from baseline
- `ownrate_v1`: n 30856 (n_eff 814.1), Brier 0.128923, paired d -0.00644961 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
