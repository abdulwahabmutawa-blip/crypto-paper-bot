# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-25T06:39:16+00:00

- predictions written: **46602**
- resolved and scored: **36354**
- annulled: **137** (rate 0.4% — OK)

- observed event rate: **0.1406**
- Brier (forecaster): 0.122195
- Brier (baseline):   0.122195
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0988** (mean group 359.91)
- **n_eff 997.3 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 35180 (n_eff 988.3), Brier 0.117454, paired d +0.00015653 — indistinguishable from baseline
- `liq_band_v1`: n 34882 (n_eff 970.7), Brier 0.117126, paired d -0.00006158 — indistinguishable from baseline
- `liqtier_v1`: n 35180 (n_eff 988.3), Brier 0.117805, paired d -0.00019434 — indistinguishable from baseline
- `momo_v1`: n 35180 (n_eff 988.3), Brier 0.117779, paired d -0.00016799 — indistinguishable from baseline
- `momo_v2`: n 34882 (n_eff 970.7), Brier 0.117689, paired d -0.00062494 — indistinguishable from baseline
- `ownrate_v1`: n 35180 (n_eff 988.3), Brier 0.123651, paired d -0.00604044 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
