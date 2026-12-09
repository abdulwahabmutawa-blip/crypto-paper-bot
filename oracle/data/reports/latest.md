# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-09T11:55:44+00:00

- predictions written: **41076**
- resolved and scored: **30546**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1519**
- Brier (forecaster): 0.130491
- Brier (baseline):   0.130491
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1041** (mean group 359.33)
- **n_eff 797.7 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 29372 (n_eff 774.1), Brier 0.125207, paired d +0.00012577 — indistinguishable from baseline
- `liq_band_v1`: n 29074 (n_eff 756.8), Brier 0.124793, paired d -0.00003682 — indistinguishable from baseline
- `liqtier_v1`: n 29372 (n_eff 774.1), Brier 0.125433, paired d -0.00010077 — indistinguishable from baseline
- `momo_v1`: n 29372 (n_eff 774.1), Brier 0.125562, paired d -0.00022934 — indistinguishable from baseline
- `momo_v2`: n 29074 (n_eff 756.8), Brier 0.124967, paired d -0.00021134 — indistinguishable from baseline
- `ownrate_v1`: n 29372 (n_eff 774.1), Brier 0.131968, paired d -0.00663586 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
