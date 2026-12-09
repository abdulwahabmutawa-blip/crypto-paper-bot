# Exit timing — the bot grading its own exits

updated 2026-12-09T15:04:57+00:00 · 47 exits audited · early/late line ±3% · MEASUREMENT ONLY

| verdict | n |
|---|---|
| TOO_EARLY | 17 |
| TOO_LATE | 9 |
| BOTH | 17 |
| WELL_TIMED | 4 |

| exit family | n | avg giveback | avg post-24h run | well-timed |
|---|---|---|---|---|
| CLIMAX | 2 | +3.0% | +13.9% | 0 |
| FUEL GONE | 6 | +3.9% | +5.0% | 1 |
| Grok scans stale | 1 | +1.6% | +3.1% | 0 |
| Hype faded | 7 | +6.1% | +10.7% | 0 |
| MOMENTUM GONE | 2 | +0.6% | +12.3% | 0 |
| PROTECTIVE STOP | 9 | +6.3% | +7.0% | 0 |
| RATCHET | 4 | +9.2% | +3.7% | 0 |
| STALLED | 12 | +1.5% | +9.7% | 3 |
| STOP-LOSS | 2 | +11.5% | +8.8% | 0 |
| TARGET | 1 | +1.9% | +13.9% | 0 |
| TURBO HOP | 1 | +0.8% | +9.8% | 0 |

## Market capture

- book since inception (08-15, $40 stake): **-66.4%** — trading P&L only (-$26.55 over 47 closed trades), deposits excluded
- account balance: $33.15 (of which **+$19.70 is deposited capital, not profit** — inferred as balance minus stake minus P&L; deposits are not tracked anywhere yet)
- BTC since inception: -19.9% (book gap **-46.5pp**) · last 24h +6.7%
- ETH since inception: -19.0% (book gap **-47.4pp**) · last 24h +6.7%

## Alpha by regime (book minus BTC, daily, paired)

**Skill is a non-negative gap on flat/red days. Green-day returns are tide, not skill.**

| regime (BTC day) | days | avg book | avg gap vs BTC |
|---|---|---|---|
| red | 19 | -1.44% | **+2.98pp** |
| flat | 85 | -0.60% | **-0.63pp** |
| green | 13 | -1.38% | **-6.36pp** |

| date | regime | book | BTC | gap |
|---|---|---|---|---|
| 2026-11-30 | flat | +0.00% | -0.67% | +0.67pp |
| 2026-12-01 | flat | +0.00% | +0.14% | -0.14pp |
| 2026-12-02 | flat | +0.00% | -1.28% | +1.28pp |
| 2026-12-03 | red | +0.00% | -10.32% | +10.32pp |
| 2026-12-04 | red | +0.00% | -13.91% | +13.91pp |
| 2026-12-05 | red | +0.00% | -5.32% | +5.32pp |
| 2026-12-06 | green | +0.00% | +7.78% | -7.78pp |
| 2026-12-07 | green | +0.00% | +2.15% | -2.15pp |
| 2026-12-08 | flat | +0.00% | -0.21% | +0.21pp |
| 2026-12-09 | green | +0.00% | +6.67% | -6.67pp |


_giveback = in-hold peak the exit surrendered; post-24h run = what the coin did after we sold. High post-run with low giveback = selling too early; high giveback = selling too late._
