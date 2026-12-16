# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-16T12:00:58+00:00

- predictions written: **43534**
- resolved and scored: **33126**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1455**
- Brier (forecaster): 0.125812
- Brier (baseline):   0.125812
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1033** (mean group 360.03)
- **n_eff 870.1 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 31952 (n_eff 852.5), Brier 0.120690, paired d +0.00020669 — indistinguishable from baseline
- `liq_band_v1`: n 31654 (n_eff 835.3), Brier 0.120377, paired d -0.00005110 — indistinguishable from baseline
- `liqtier_v1`: n 31952 (n_eff 852.5), Brier 0.121066, paired d -0.00016887 — indistinguishable from baseline
- `momo_v1`: n 31952 (n_eff 852.5), Brier 0.121102, paired d -0.00020464 — indistinguishable from baseline
- `momo_v2`: n 31654 (n_eff 835.3), Brier 0.120731, paired d -0.00040565 — indistinguishable from baseline
- `ownrate_v1`: n 31952 (n_eff 852.5), Brier 0.127197, paired d -0.00629964 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
