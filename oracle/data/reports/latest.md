# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-12T15:04:06+00:00

- predictions written: **42136**
- resolved and scored: **31662**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1488**
- Brier (forecaster): 0.128222
- Brier (baseline):   0.128222
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1042** (mean group 359.76)
- **n_eff 825.1 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 30488 (n_eff 804.1), Brier 0.123003, paired d +0.00016186 — indistinguishable from baseline
- `liq_band_v1`: n 30190 (n_eff 786.9), Brier 0.122631, paired d -0.00004368 — indistinguishable from baseline
- `liqtier_v1`: n 30488 (n_eff 804.1), Brier 0.123294, paired d -0.00012989 — indistinguishable from baseline
- `momo_v1`: n 30488 (n_eff 804.1), Brier 0.123384, paired d -0.00021906 — indistinguishable from baseline
- `momo_v2`: n 30190 (n_eff 786.9), Brier 0.122889, paired d -0.00030163 — indistinguishable from baseline
- `ownrate_v1`: n 30488 (n_eff 804.1), Brier 0.129649, paired d -0.00648490 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
