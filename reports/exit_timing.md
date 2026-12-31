# Exit timing — the bot grading its own exits

updated 2026-12-31T05:54:31+00:00 · 47 exits audited · early/late line ±3% · MEASUREMENT ONLY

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
- BTC since inception: -18.6% (book gap **-47.8pp**) · last 24h +2.6%
- ETH since inception: -12.3% (book gap **-54.1pp**) · last 24h +3.5%

## Alpha by regime (book minus BTC, daily, paired)

**Skill is a non-negative gap on flat/red days. Green-day returns are tide, not skill.**

| regime (BTC day) | days | avg book | avg gap vs BTC |
|---|---|---|---|
| red | 24 | -1.14% | **+3.15pp** |
| flat | 96 | -0.53% | **-0.55pp** |
| green | 19 | -0.94% | **-5.54pp** |

| date | regime | book | BTC | gap |
|---|---|---|---|---|
| 2026-12-22 | green | +0.00% | +6.63% | -6.63pp |
| 2026-12-23 | red | +0.00% | -2.01% | +2.01pp |
| 2026-12-24 | green | +0.00% | +4.56% | -4.56pp |
| 2026-12-25 | flat | +0.00% | +1.41% | -1.41pp |
| 2026-12-26 | flat | +0.00% | -1.12% | +1.12pp |
| 2026-12-27 | flat | +0.00% | -0.13% | +0.13pp |
| 2026-12-28 | flat | +0.00% | -0.52% | +0.52pp |
| 2026-12-29 | flat | +0.00% | -1.94% | +1.94pp |
| 2026-12-30 | green | +0.00% | +4.00% | -4.00pp |
| 2026-12-31 | green | +0.00% | +2.65% | -2.65pp |


_giveback = in-hold peak the exit surrendered; post-24h run = what the coin did after we sold. High post-run with low giveback = selling too early; high giveback = selling too late._
