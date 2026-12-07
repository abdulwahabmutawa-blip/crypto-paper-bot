# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-07T08:49:47+00:00

- predictions written: **40366**
- resolved and scored: **29799**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1542**
- Brier (forecaster): 0.132163
- Brier (baseline):   0.132163
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1037** (mean group 358.98)
- **n_eff 781.3 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 28625 (n_eff 756.0), Brier 0.126829, paired d +0.00010853 — indistinguishable from baseline
- `liq_band_v1`: n 28327 (n_eff 738.7), Brier 0.126384, paired d -0.00002101 — indistinguishable from baseline
- `liqtier_v1`: n 28625 (n_eff 756.0), Brier 0.127021, paired d -0.00008285 — indistinguishable from baseline
- `momo_v1`: n 28625 (n_eff 756.0), Brier 0.127180, paired d -0.00024246 — indistinguishable from baseline
- `momo_v2`: n 28327 (n_eff 738.7), Brier 0.126503, paired d -0.00014054 — indistinguishable from baseline
- `ownrate_v1`: n 28625 (n_eff 756.0), Brier 0.133696, paired d -0.00675850 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
