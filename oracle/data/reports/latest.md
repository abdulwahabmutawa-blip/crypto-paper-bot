# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-27T06:10:59+00:00

- predictions written: **47263**
- resolved and scored: **37053**
- annulled: **147** (rate 0.4% — OK)

- observed event rate: **0.1397**
- Brier (forecaster): 0.121509
- Brier (baseline):   0.121509
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.0978** (mean group 359.71)
- **n_eff 1027.2 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 35879 (n_eff 1020.3), Brier 0.116877, paired d +0.00011428 — indistinguishable from baseline
- `liq_band_v1`: n 35581 (n_eff 1002.6), Brier 0.116512, paired d -0.00006139 — indistinguishable from baseline
- `liqtier_v1`: n 35879 (n_eff 1020.3), Brier 0.117171, paired d -0.00017943 — indistinguishable from baseline
- `momo_v1`: n 35879 (n_eff 1020.3), Brier 0.117143, paired d -0.00015215 — indistinguishable from baseline
- `momo_v2`: n 35581 (n_eff 1002.6), Brier 0.117154, paired d -0.00070420 — indistinguishable from baseline
- `ownrate_v1`: n 35879 (n_eff 1020.3), Brier 0.122961, paired d -0.00596929 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
