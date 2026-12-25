# Exit timing — the bot grading its own exits

updated 2026-12-25T12:35:29+00:00 · 47 exits audited · early/late line ±3% · MEASUREMENT ONLY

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
- BTC since inception: -20.1% (book gap **-46.3pp**) · last 24h +2.4%
- ETH since inception: -14.4% (book gap **-51.9pp**) · last 24h +3.2%

## Alpha by regime (book minus BTC, daily, paired)

**Skill is a non-negative gap on flat/red days. Green-day returns are tide, not skill.**

| regime (BTC day) | days | avg book | avg gap vs BTC |
|---|---|---|---|
| red | 24 | -1.14% | **+3.15pp** |
| flat | 91 | -0.56% | **-0.60pp** |
| green | 18 | -0.99% | **-5.61pp** |

| date | regime | book | BTC | gap |
|---|---|---|---|---|
| 2026-12-16 | flat | +0.00% | -0.61% | +0.61pp |
| 2026-12-17 | flat | +0.00% | +1.83% | -1.83pp |
| 2026-12-18 | green | +0.00% | +2.00% | -2.00pp |
| 2026-12-19 | green | +0.00% | +2.92% | -2.92pp |
| 2026-12-20 | flat | +0.00% | -1.35% | +1.35pp |
| 2026-12-21 | red | +0.00% | -3.00% | +3.00pp |
| 2026-12-22 | green | +0.00% | +6.63% | -6.63pp |
| 2026-12-23 | red | +0.00% | -2.01% | +2.01pp |
| 2026-12-24 | green | +0.00% | +4.56% | -4.56pp |
| 2026-12-25 | green | +0.00% | +2.39% | -2.39pp |


_giveback = in-hold peak the exit surrendered; post-24h run = what the coin did after we sold. High post-run with low giveback = selling too early; high giveback = selling too late._
