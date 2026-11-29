# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-11-29T07:54:58+00:00

- predictions written: **37904**
- resolved and scored: **26689**
- annulled: **123** (rate 0.5% — OK)

- observed event rate: **0.1665**
- Brier (forecaster): 0.141045
- Brier (baseline):   0.141045
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0985** (mean group 355.81)
- **n_eff 742.6 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 25515 (n_eff 710.1), Brier 0.135558, paired d +0.00003284 — indistinguishable from baseline
- `liq_band_v1`: n 25217 (n_eff 691.6), Brier 0.135019, paired d +0.00002900 — indistinguishable from baseline
- `liqtier_v1`: n 25515 (n_eff 710.1), Brier 0.135609, paired d -0.00001790 — indistinguishable from baseline
- `momo_v1`: n 25515 (n_eff 710.1), Brier 0.135836, paired d -0.00024432 — indistinguishable from baseline
- `momo_v2`: n 25217 (n_eff 691.6), Brier 0.135051, paired d -0.00000347 — indistinguishable from baseline
- `ownrate_v1`: n 25515 (n_eff 710.1), Brier 0.142542, paired d -0.00695042 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
