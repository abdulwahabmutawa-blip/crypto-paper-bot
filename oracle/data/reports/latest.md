# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-11T15:37:27+00:00

- predictions written: **41782**
- resolved and scored: **31292**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1497**
- Brier (forecaster): 0.128924
- Brier (baseline):   0.128924
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1042** (mean group 359.64)
- **n_eff 815.2 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 30118 (n_eff 793.3), Brier 0.123684, paired d +0.00014677 — indistinguishable from baseline
- `liq_band_v1`: n 29820 (n_eff 776.1), Brier 0.123297, paired d -0.00004311 — indistinguishable from baseline
- `liqtier_v1`: n 30118 (n_eff 793.3), Brier 0.123950, paired d -0.00011896 — indistinguishable from baseline
- `momo_v1`: n 30118 (n_eff 793.3), Brier 0.124055, paired d -0.00022343 — indistinguishable from baseline
- `momo_v2`: n 29820 (n_eff 776.1), Brier 0.123526, paired d -0.00027174 — indistinguishable from baseline
- `ownrate_v1`: n 30118 (n_eff 793.3), Brier 0.130369, paired d -0.00653761 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
