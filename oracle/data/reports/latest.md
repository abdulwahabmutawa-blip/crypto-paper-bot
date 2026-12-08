# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-08T11:09:44+00:00

- predictions written: **40720**
- resolved and scored: **30174**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1529**
- Brier (forecaster): 0.131229
- Brier (baseline):   0.131229
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1042** (mean group 359.17)
- **n_eff 787.6 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 29000 (n_eff 763.2), Brier 0.125911, paired d +0.00012227 — indistinguishable from baseline
- `liq_band_v1`: n 28702 (n_eff 745.9), Brier 0.125485, paired d -0.00002816 — indistinguishable from baseline
- `liqtier_v1`: n 29000 (n_eff 763.2), Brier 0.126126, paired d -0.00009203 — indistinguishable from baseline
- `momo_v1`: n 29000 (n_eff 763.2), Brier 0.126270, paired d -0.00023589 — indistinguishable from baseline
- `momo_v2`: n 28702 (n_eff 745.9), Brier 0.125625, paired d -0.00016796 — indistinguishable from baseline
- `ownrate_v1`: n 29000 (n_eff 763.2), Brier 0.132749, paired d -0.00671553 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
