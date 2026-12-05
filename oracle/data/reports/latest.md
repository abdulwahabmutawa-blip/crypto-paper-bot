# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-05T08:13:25+00:00

- predictions written: **39656**
- resolved and scored: **29030**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1566**
- Brier (forecaster): 0.133931
- Brier (baseline):   0.133931
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1034** (mean group 358.35)
- **n_eff 764.7 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 27856 (n_eff 737.7), Brier 0.128527, paired d +0.00010924 — indistinguishable from baseline
- `liq_band_v1`: n 27558 (n_eff 720.2), Brier 0.128072, paired d -0.00000860 — indistinguishable from baseline
- `liqtier_v1`: n 27856 (n_eff 737.7), Brier 0.128703, paired d -0.00006630 — indistinguishable from baseline
- `momo_v1`: n 27856 (n_eff 737.7), Brier 0.128890, paired d -0.00025389 — indistinguishable from baseline
- `momo_v2`: n 27558 (n_eff 720.2), Brier 0.128136, paired d -0.00007192 — indistinguishable from baseline
- `ownrate_v1`: n 27856 (n_eff 737.7), Brier 0.135450, paired d -0.00681336 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
