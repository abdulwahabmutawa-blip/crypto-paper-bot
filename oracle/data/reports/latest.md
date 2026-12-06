# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-06T08:03:52+00:00

- predictions written: **40011**
- resolved and scored: **29416**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1555**
- Brier (forecaster): 0.133127
- Brier (baseline):   0.133127
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1033** (mean group 358.69)
- **n_eff 774.9 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 28242 (n_eff 748.8), Brier 0.127778, paired d +0.00009280 — indistinguishable from baseline
- `liq_band_v1`: n 27944 (n_eff 731.3), Brier 0.127314, paired d -0.00001534 — indistinguishable from baseline
- `liqtier_v1`: n 28242 (n_eff 748.8), Brier 0.127948, paired d -0.00007671 — indistinguishable from baseline
- `momo_v1`: n 28242 (n_eff 748.8), Brier 0.128112, paired d -0.00024119 — indistinguishable from baseline
- `momo_v2`: n 27944 (n_eff 731.3), Brier 0.127421, paired d -0.00012300 — indistinguishable from baseline
- `ownrate_v1`: n 28242 (n_eff 748.8), Brier 0.134663, paired d -0.00679163 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
