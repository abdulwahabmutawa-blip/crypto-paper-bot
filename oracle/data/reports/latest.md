# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-29T07:33:48+00:00

- predictions written: **47929**
- resolved and scored: **37747**
- annulled: **157** (rate 0.4% — OK)

- observed event rate: **0.1385**
- Brier (forecaster): 0.120633
- Brier (baseline):   0.120633
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0973** (mean group 359.47)
- **n_eff 1052.5 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 36573 (n_eff 1047.5), Brier 0.116083, paired d +0.00009010 — indistinguishable from baseline
- `liq_band_v1`: n 36275 (n_eff 1029.9), Brier 0.115699, paired d -0.00006289 — indistinguishable from baseline
- `liqtier_v1`: n 36573 (n_eff 1047.5), Brier 0.116338, paired d -0.00016452 — indistinguishable from baseline
- `momo_v1`: n 36573 (n_eff 1047.5), Brier 0.116310, paired d -0.00013624 — indistinguishable from baseline
- `momo_v2`: n 36275 (n_eff 1029.9), Brier 0.116413, paired d -0.00077650 — indistinguishable from baseline
- `ownrate_v1`: n 36573 (n_eff 1047.5), Brier 0.122085, paired d -0.00591140 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
