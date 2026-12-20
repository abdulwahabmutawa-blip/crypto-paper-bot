# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-20T05:32:48+00:00

- predictions written: **44923**
- resolved and scored: **34566**
- annulled: **128** (rate 0.4% — OK)

- observed event rate: **0.1426**
- Brier (forecaster): 0.123656
- Brier (baseline):   0.123656
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1022** (mean group 360.03)
- **n_eff 917.2 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 33392 (n_eff 903.2), Brier 0.118629, paired d +0.00024781 — indistinguishable from baseline
- `liq_band_v1`: n 33094 (n_eff 886.0), Brier 0.118373, paired d -0.00006077 — indistinguishable from baseline
- `liqtier_v1`: n 33392 (n_eff 903.2), Brier 0.119085, paired d -0.00020773 — indistinguishable from baseline
- `momo_v1`: n 33392 (n_eff 903.2), Brier 0.119077, paired d -0.00020016 — indistinguishable from baseline
- `momo_v2`: n 33094 (n_eff 886.0), Brier 0.118758, paired d -0.00044506 — indistinguishable from baseline
- `ownrate_v1`: n 33392 (n_eff 903.2), Brier 0.125049, paired d -0.00617180 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
