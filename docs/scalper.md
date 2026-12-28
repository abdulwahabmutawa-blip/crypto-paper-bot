# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-28T06:19:57+00:00 · runs 8705 · equity **$434.15** (-56.59%) · cash $38.80 · open 9/10 · round trips 2868

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-564.85 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2450 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 418 | 47% | -0.26% | 41% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-28T06:18 | LTCUSDT | surge | STOP | 17.5 | -3.25% | $-1.30 |
| 2026-12-28T06:01 | BANKUSDT | surge | TARGET | 1.8 | +2.75% | $+1.06 |
| 2026-12-28T05:11 | ALGOUSDT | bottom | TARGET | 5.2 | +2.75% | $+1.02 |
| 2026-12-28T03:44 | ZILUSDT | surge | STOP | 1.0 | -3.25% | $-1.27 |
| 2026-12-28T03:44 | STRKUSDT | bottom | STOP | 3.5 | -3.25% | $-1.23 |
| 2026-12-28T03:12 | BCHUSDT | surge | STOP | 7.8 | -3.25% | $-1.34 |
| 2026-12-28T02:40 | CRCLBUSDT | surge | STOP | 17.0 | -3.25% | $-1.34 |
| 2026-12-28T01:51 | SOXSBUSDT | surge | TARGET | 0.2 | +2.75% | $+1.05 |
| 2026-12-28T01:51 | HOMEUSDT | surge | TARGET | 2.8 | +2.75% | $+1.04 |
| 2026-12-28T01:19 | MONUSDT | bottom | TARGET | 1.2 | +2.75% | $+1.04 |
| 2026-12-28T00:15 | ALLOUSDT | surge | STOP | 12.0 | -3.25% | $-1.25 |
| 2026-12-27T23:59 | SOXLBUSDT | surge | STOP | 2.0 | -3.25% | $-1.26 |
| 2026-12-27T23:59 | ZKCUSDT | bottom | STOP | 21.2 | -3.25% | $-1.29 |
| 2026-12-27T23:43 | PUMPUSDT | surge | STOP | 2.5 | -3.25% | $-1.25 |
| 2026-12-27T22:55 | 牛来USDT | surge | STOP | 6.0 | -3.25% | $-1.27 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-27T07:19 | BEAMXUSDT | surge | 0.00345 | 0.003372 | -2.26% |
| 2026-12-28T01:19 | MIRAUSDT | bottom | 0.0252 | 0.02482 | -1.51% |
| 2026-12-28T02:07 | SOXSBUSDT | surge | 39.1 | 39.34 | +0.61% |
| 2026-12-28T03:44 | EULUSDT | bottom | 0.68 | 0.683 | +0.44% |
| 2026-12-28T05:11 | SKYUSDT | surge | 0.04472 | 0.04442 | -0.67% |
| 2026-12-28T05:11 | MSTRBUSDT | bottom | 63.08 | 63.05 | -0.05% |
| 2026-12-28T06:01 | BANKUSDT | surge | 0.0142 | 0.0142 | +0.00% |
| 2026-12-28T06:18 | HYPERUSDT | surge | 0.0335 | 0.0338 | +0.90% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
