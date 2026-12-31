# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-31T07:06:05+00:00

- predictions written: **48591**
- resolved and scored: **38431**
- annulled: **167** (rate 0.4% — OK)

- observed event rate: **0.1373**
- Brier (forecaster): 0.119760
- Brier (baseline):   0.119760
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0968** (mean group 359.14)
- **n_eff 1077.0 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 37257 (n_eff 1074.0), Brier 0.115248, paired d +0.00010594 — indistinguishable from baseline
- `liq_band_v1`: n 36959 (n_eff 1056.4), Brier 0.114886, paired d -0.00006565 — indistinguishable from baseline
- `liqtier_v1`: n 37257 (n_eff 1074.0), Brier 0.115514, paired d -0.00015978 — indistinguishable from baseline
- `momo_v1`: n 37257 (n_eff 1074.0), Brier 0.115479, paired d -0.00012486 — indistinguishable from baseline
- `momo_v2`: n 36959 (n_eff 1056.4), Brier 0.115656, paired d -0.00083612 — indistinguishable from baseline
- `ownrate_v1`: n 37257 (n_eff 1074.0), Brier 0.121163, paired d -0.00580856 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
