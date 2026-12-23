# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-23T06:29:29+00:00

- predictions written: **45932**
- resolved and scored: **35648**
- annulled: **131** (rate 0.4% — OK)

- observed event rate: **0.1415**
- Brier (forecaster): 0.122848
- Brier (baseline):   0.122848
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0999** (mean group 360.05)
- **n_eff 966.7 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 34474 (n_eff 955.6), Brier 0.118017, paired d +0.00017441 — indistinguishable from baseline
- `liq_band_v1`: n 34176 (n_eff 938.2), Brier 0.117701, paired d -0.00006177 — indistinguishable from baseline
- `liqtier_v1`: n 34474 (n_eff 955.6), Brier 0.118398, paired d -0.00020566 — indistinguishable from baseline
- `momo_v1`: n 34474 (n_eff 955.6), Brier 0.118373, paired d -0.00018120 — indistinguishable from baseline
- `momo_v2`: n 34176 (n_eff 938.2), Brier 0.118178, paired d -0.00053868 — indistinguishable from baseline
- `ownrate_v1`: n 34474 (n_eff 955.6), Brier 0.124316, paired d -0.00612441 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
