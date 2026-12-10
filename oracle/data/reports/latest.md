# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-10T14:49:23+00:00

- predictions written: **41432**
- resolved and scored: **30919**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1509**
- Brier (forecaster): 0.129722
- Brier (baseline):   0.129722
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1041** (mean group 359.49)
- **n_eff 806.9 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 29745 (n_eff 784.1), Brier 0.124464, paired d +0.00013353 — indistinguishable from baseline
- `liq_band_v1`: n 29447 (n_eff 766.9), Brier 0.124061, paired d -0.00003995 — indistinguishable from baseline
- `liqtier_v1`: n 29745 (n_eff 784.1), Brier 0.124707, paired d -0.00010987 — indistinguishable from baseline
- `momo_v1`: n 29745 (n_eff 784.1), Brier 0.124825, paired d -0.00022709 — indistinguishable from baseline
- `momo_v2`: n 29447 (n_eff 766.9), Brier 0.124260, paired d -0.00023893 — indistinguishable from baseline
- `ownrate_v1`: n 29745 (n_eff 784.1), Brier 0.131176, paired d -0.00657888 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
