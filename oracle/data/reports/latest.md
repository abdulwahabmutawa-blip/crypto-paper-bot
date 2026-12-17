# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-17T06:21:51+00:00

- predictions written: **43880**
- resolved and scored: **33489**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1448**
- Brier (forecaster): 0.125287
- Brier (baseline):   0.125287
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1029** (mean group 360.06)
- **n_eff 882.5 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 32315 (n_eff 865.8), Brier 0.120185, paired d +0.00022377 — indistinguishable from baseline
- `liq_band_v1`: n 32017 (n_eff 848.6), Brier 0.119895, paired d -0.00005532 — indistinguishable from baseline
- `liqtier_v1`: n 32315 (n_eff 865.8), Brier 0.120587, paired d -0.00017843 — indistinguishable from baseline
- `momo_v1`: n 32315 (n_eff 865.8), Brier 0.120608, paired d -0.00019968 — indistinguishable from baseline
- `momo_v2`: n 32017 (n_eff 848.6), Brier 0.120263, paired d -0.00042413 — indistinguishable from baseline
- `ownrate_v1`: n 32315 (n_eff 865.8), Brier 0.126677, paired d -0.00626839 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
