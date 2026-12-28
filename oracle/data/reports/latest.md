# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-28T07:07:53+00:00

- predictions written: **47595**
- resolved and scored: **37404**
- annulled: **152** (rate 0.4% — OK)

- observed event rate: **0.1391**
- Brier (forecaster): 0.121037
- Brier (baseline):   0.121037
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0976** (mean group 359.63)
- **n_eff 1039.3 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 36230 (n_eff 1033.3), Brier 0.116446, paired d +0.00010205 — indistinguishable from baseline
- `liq_band_v1`: n 35932 (n_eff 1015.6), Brier 0.116071, paired d -0.00006180 — indistinguishable from baseline
- `liqtier_v1`: n 36230 (n_eff 1033.3), Brier 0.116722, paired d -0.00017358 — indistinguishable from baseline
- `momo_v1`: n 36230 (n_eff 1033.3), Brier 0.116692, paired d -0.00014344 — indistinguishable from baseline
- `momo_v2`: n 35932 (n_eff 1015.6), Brier 0.116754, paired d -0.00074534 — indistinguishable from baseline
- `ownrate_v1`: n 36230 (n_eff 1033.3), Brier 0.122499, paired d -0.00595065 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
