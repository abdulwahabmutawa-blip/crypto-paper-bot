# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-01T16:28:29+00:00

- predictions written: **38598**
- resolved and scored: **27476**
- annulled: **125** (rate 0.4% — OK)

- observed event rate: **0.1628**
- Brier (forecaster): 0.138392
- Brier (baseline):   0.138392
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1007** (mean group 356.79)
- **n_eff 745.8 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 26302 (n_eff 715.2), Brier 0.132923, paired d +0.00006007 — indistinguishable from baseline
- `liq_band_v1`: n 26004 (n_eff 697.2), Brier 0.132407, paired d +0.00001854 — indistinguishable from baseline
- `liqtier_v1`: n 26302 (n_eff 715.2), Brier 0.133021, paired d -0.00003841 — indistinguishable from baseline
- `momo_v1`: n 26302 (n_eff 715.2), Brier 0.133230, paired d -0.00024680 — indistinguishable from baseline
- `momo_v2`: n 26004 (n_eff 697.2), Brier 0.132458, paired d -0.00003236 — indistinguishable from baseline
- `ownrate_v1`: n 26302 (n_eff 715.2), Brier 0.139882, paired d -0.00689911 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
