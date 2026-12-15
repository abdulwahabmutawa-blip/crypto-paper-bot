# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-15T19:52:24+00:00

- predictions written: **43186**
- resolved and scored: **32764**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1462**
- Brier (forecaster): 0.126299
- Brier (baseline):   0.126299
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1037** (mean group 360.01)
- **n_eff 856.9 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 31590 (n_eff 838.5), Brier 0.121147, paired d +0.00019960 — indistinguishable from baseline
- `liq_band_v1`: n 31292 (n_eff 821.3), Brier 0.120822, paired d -0.00004923 — indistinguishable from baseline
- `liqtier_v1`: n 31590 (n_eff 838.5), Brier 0.121506, paired d -0.00015972 — indistinguishable from baseline
- `momo_v1`: n 31590 (n_eff 838.5), Brier 0.121554, paired d -0.00020708 — indistinguishable from baseline
- `momo_v2`: n 31292 (n_eff 821.3), Brier 0.121151, paired d -0.00037812 — indistinguishable from baseline
- `ownrate_v1`: n 31590 (n_eff 838.5), Brier 0.127693, paired d -0.00634648 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
