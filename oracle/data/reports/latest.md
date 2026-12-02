# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-02T21:52:05+00:00

- predictions written: **38949**
- resolved and scored: **27862**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1611**
- Brier (forecaster): 0.137203
- Brier (baseline):   0.137203
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1016** (mean group 357.16)
- **n_eff 749.4 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 26688 (n_eff 719.8), Brier 0.131750, paired d +0.00007033 — indistinguishable from baseline
- `liq_band_v1`: n 26390 (n_eff 701.9), Brier 0.131246, paired d +0.00001156 — indistinguishable from baseline
- `liqtier_v1`: n 26688 (n_eff 719.8), Brier 0.131866, paired d -0.00004578 — indistinguishable from baseline
- `momo_v1`: n 26688 (n_eff 719.8), Brier 0.132066, paired d -0.00024649 — indistinguishable from baseline
- `momo_v2`: n 26390 (n_eff 701.9), Brier 0.131297, paired d -0.00003943 — indistinguishable from baseline
- `ownrate_v1`: n 26688 (n_eff 719.8), Brier 0.138692, paired d -0.00687200 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
