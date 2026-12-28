# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-28T05:46:38+00:00 · runs 8703 · equity **$434.15** (-56.58%) · cash $38.42 · open 9/10 · round trips 2866

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-564.61 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2448 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 418 | 47% | -0.26% | 41% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-27T21:48 | BARDUSDT | surge | STOP | 13.5 | -3.25% | $-1.30 |
| 2026-12-27T20:47 | INITUSDT | surge | STOP | 1.8 | -3.25% | $-1.29 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-27T07:19 | BEAMXUSDT | surge | 0.00345 | 0.003382 | -1.97% |
| 2026-12-27T12:33 | LTCUSDT | surge | 42.65 | 41.74 | -2.13% |
| 2026-12-28T01:19 | MIRAUSDT | bottom | 0.0252 | 0.02463 | -2.26% |
| 2026-12-28T02:07 | SOXSBUSDT | surge | 39.1 | 39.36 | +0.66% |
| 2026-12-28T03:44 | EULUSDT | bottom | 0.68 | 0.682 | +0.29% |
| 2026-12-28T04:00 | BANKUSDT | surge | 0.0139 | 0.0143 | +2.88% |
| 2026-12-28T05:11 | SKYUSDT | surge | 0.04472 | 0.04441 | -0.69% |
| 2026-12-28T05:11 | MSTRBUSDT | bottom | 63.08 | 63.17 | +0.14% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
