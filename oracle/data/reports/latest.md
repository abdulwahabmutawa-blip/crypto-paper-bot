# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-14T14:43:36+00:00

- predictions written: **42838**
- resolved and scored: **32398**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1468**
- Brier (forecaster): 0.126790
- Brier (baseline):   0.126790
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1042** (mean group 359.94)
- **n_eff 843.6 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 31224 (n_eff 824.3), Brier 0.121612, paired d +0.00018574 — indistinguishable from baseline
- `liq_band_v1`: n 30926 (n_eff 807.2), Brier 0.121267, paired d -0.00004552 — indistinguishable from baseline
- `liqtier_v1`: n 31224 (n_eff 824.3), Brier 0.121946, paired d -0.00014839 — indistinguishable from baseline
- `momo_v1`: n 31224 (n_eff 824.3), Brier 0.122011, paired d -0.00021324 — indistinguishable from baseline
- `momo_v2`: n 30926 (n_eff 807.2), Brier 0.121569, paired d -0.00034792 — indistinguishable from baseline
- `ownrate_v1`: n 31224 (n_eff 824.3), Brier 0.128193, paired d -0.00639505 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
