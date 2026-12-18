# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-18T05:46:44+00:00

- predictions written: **44229**
- resolved and scored: **33848**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1441**
- Brier (forecaster): 0.124746
- Brier (baseline):   0.124746
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1026** (mean group 360.05)
- **n_eff 894.2 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 32674 (n_eff 878.5), Brier 0.119667, paired d +0.00023437 — indistinguishable from baseline
- `liq_band_v1`: n 32376 (n_eff 861.3), Brier 0.119392, paired d -0.00005834 — indistinguishable from baseline
- `liqtier_v1`: n 32674 (n_eff 878.5), Brier 0.120092, paired d -0.00019063 — indistinguishable from baseline
- `momo_v1`: n 32674 (n_eff 878.5), Brier 0.120101, paired d -0.00019919 — indistinguishable from baseline
- `momo_v2`: n 32376 (n_eff 861.3), Brier 0.119768, paired d -0.00043413 — indistinguishable from baseline
- `ownrate_v1`: n 32674 (n_eff 878.5), Brier 0.126119, paired d -0.00621767 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
