# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-11-30T08:56:16+00:00

- predictions written: **38251**
- resolved and scored: **27086**
- annulled: **124** (rate 0.5% — OK)

- observed event rate: **0.1646**
- Brier (forecaster): 0.139681
- Brier (baseline):   0.139681
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0997** (mean group 356.35)
- **n_eff 743.9 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 25912 (n_eff 712.3), Brier 0.134206, paired d +0.00004403 — indistinguishable from baseline
- `liq_band_v1`: n 25614 (n_eff 694.1), Brier 0.133676, paired d +0.00002310 — indistinguishable from baseline
- `liqtier_v1`: n 25912 (n_eff 712.3), Brier 0.134281, paired d -0.00003123 — indistinguishable from baseline
- `momo_v1`: n 25912 (n_eff 712.3), Brier 0.134498, paired d -0.00024777 — indistinguishable from baseline
- `momo_v2`: n 25614 (n_eff 694.1), Brier 0.133716, paired d -0.00001721 — indistinguishable from baseline
- `ownrate_v1`: n 25912 (n_eff 712.3), Brier 0.141165, paired d -0.00691532 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
