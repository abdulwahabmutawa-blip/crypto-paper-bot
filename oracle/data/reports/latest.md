# Oracle scoreboard

generation `gen-000-baserate` · forecaster `baserate_v1` · 2026-12-04T01:28:19+00:00

- predictions written: **39302**
- resolved and scored: **28641**
- annulled: **126** (rate 0.4% — OK)

- observed event rate: **0.1582**
- Brier (forecaster): 0.135065
- Brier (baseline):   0.135065
- paired mean d: 0.00000000 (sd 0.000000)
- cluster rho: **0.1026** (mean group 357.97)
- **n_eff 761.1 / 100 required**

> **verdict: indistinguishable from baseline** (90% CI [0.0, 0.0])

## Comparators (phase 1 — paired vs baseline on shared resolutions)

- `age_v1`: n 27467 (n_eff 733.2), Brier 0.129650, paired d +0.00009411 — indistinguishable from baseline
- `liq_band_v1`: n 27169 (n_eff 715.6), Brier 0.129179, paired d -0.00000394 — indistinguishable from baseline
- `liqtier_v1`: n 27467 (n_eff 733.2), Brier 0.129804, paired d -0.00005953 — indistinguishable from baseline
- `momo_v1`: n 27467 (n_eff 733.2), Brier 0.130001, paired d -0.00025666 — indistinguishable from baseline
- `momo_v2`: n 27169 (n_eff 715.6), Brier 0.129227, paired d -0.00005150 — indistinguishable from baseline
- `ownrate_v1`: n 27467 (n_eff 733.2), Brier 0.136566, paired d -0.00682207 — worse than baseline

_AUC, precision, recall and hit rate are deliberately absent — see oracle/README.md._
