# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-22T07:03:27+00:00

- predictions written: **45596**
- resolved and scored: **35292**
- annulled: **130** (rate 0.4% — OK)

- observed event rate: **0.1418**
- Brier (forecaster): 0.123092
- Brier (baseline):   0.123092
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1007** (mean group 360.09)
- **n_eff 949.8 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 34118 (n_eff 937.8), Brier 0.118201, paired d +0.00019417 — indistinguishable from baseline
- `liq_band_v1`: n 33820 (n_eff 920.5), Brier 0.117900, paired d -0.00006098 — indistinguishable from baseline
- `liqtier_v1`: n 34118 (n_eff 937.8), Brier 0.118607, paired d -0.00021173 — indistinguishable from baseline
- `momo_v1`: n 34118 (n_eff 937.8), Brier 0.118588, paired d -0.00019234 — indistinguishable from baseline
- `momo_v2`: n 33820 (n_eff 920.5), Brier 0.118340, paired d -0.00050165 — indistinguishable from baseline
- `ownrate_v1`: n 34118 (n_eff 937.8), Brier 0.124544, paired d -0.00614829 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
