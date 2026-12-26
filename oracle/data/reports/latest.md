# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-26T06:25:18+00:00

- predictions written: **46931**
- resolved and scored: **36705**
- annulled: **142** (rate 0.4% — OK)

- observed event rate: **0.1401**
- Brier (forecaster): 0.121844
- Brier (baseline):   0.121844
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0983** (mean group 359.83)
- **n_eff 1012.2 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 35531 (n_eff 1004.2), Brier 0.117159, paired d +0.00013517 — indistinguishable from baseline
- `liq_band_v1`: n 35233 (n_eff 986.6), Brier 0.116811, paired d -0.00006135 — indistinguishable from baseline
- `liqtier_v1`: n 35531 (n_eff 1004.2), Brier 0.117481, paired d -0.00018719 — indistinguishable from baseline
- `momo_v1`: n 35531 (n_eff 1004.2), Brier 0.117452, paired d -0.00015827 — indistinguishable from baseline
- `momo_v2`: n 35233 (n_eff 986.6), Brier 0.117417, paired d -0.00066730 — indistinguishable from baseline
- `ownrate_v1`: n 35531 (n_eff 1004.2), Brier 0.123295, paired d -0.00600120 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
