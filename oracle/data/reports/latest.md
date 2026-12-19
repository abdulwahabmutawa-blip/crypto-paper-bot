# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-19T05:39:06+00:00

- predictions written: **44576**
- resolved and scored: **34207**
- annulled: **127** (rate 0.4% — OK)

- observed event rate: **0.1433**
- Brier (forecaster): 0.124216
- Brier (baseline):   0.124216
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1024** (mean group 360.04)
- **n_eff 906.1 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 33033 (n_eff 891.3), Brier 0.119167, paired d +0.00023855 — indistinguishable from baseline
- `liq_band_v1`: n 32735 (n_eff 874.1), Brier 0.118899, paired d -0.00006029 — indistinguishable from baseline
- `liqtier_v1`: n 33033 (n_eff 891.3), Brier 0.119603, paired d -0.00019796 — indistinguishable from baseline
- `momo_v1`: n 33033 (n_eff 891.3), Brier 0.119605, paired d -0.00019944 — indistinguishable from baseline
- `momo_v2`: n 32735 (n_eff 874.1), Brier 0.119278, paired d -0.00043927 — indistinguishable from baseline
- `ownrate_v1`: n 33033 (n_eff 891.3), Brier 0.125600, paired d -0.00619432 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
