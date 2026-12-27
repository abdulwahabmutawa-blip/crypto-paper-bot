# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-27T23:12:22+00:00 · runs 8678 · equity **$436.71** (-56.33%) · cash $0.00 · open 10/10 · round trips 2854

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-558.55 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2440 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 414 | 47% | -0.26% | 41% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-27T22:55 | 牛来USDT | surge | STOP | 6.0 | -3.25% | $-1.27 |
| 2026-12-27T21:48 | BARDUSDT | surge | STOP | 13.5 | -3.25% | $-1.30 |
| 2026-12-27T20:47 | INITUSDT | surge | STOP | 1.8 | -3.25% | $-1.29 |
| 2026-12-27T19:14 | NIGHTUSDT | surge | TARGET | 14.5 | +2.75% | $+1.10 |
| 2026-12-27T18:59 | ZILUSDT | surge | TARGET | 4.8 | +2.75% | $+1.07 |
| 2026-12-27T16:40 | SUIUSDT | bottom | TIME | 24.0 | +0.45% | $+0.18 |
| 2026-12-27T13:50 | UNIUSDT | surge | STOP | 5.0 | -3.25% | $-1.30 |
| 2026-12-27T12:33 | COWUSDT | bottom | TARGET | 11.5 | +2.75% | $+1.07 |
| 2026-12-27T12:03 | PROMUSDT | surge | STOP | 0.0 | -3.25% | $-1.29 |
| 2026-12-27T11:32 | CAKEUSDT | surge | TIME | 24.0 | -1.16% | $-0.47 |
| 2026-12-27T09:29 | PIXELUSDT | surge | TARGET | 1.2 | +2.75% | $+1.10 |
| 2026-12-27T03:30 | KAVAUSDT | surge | TIME | 24.0 | -0.25% | $-0.10 |
| 2026-12-27T02:23 | GUNUSDT | bottom | TARGET | 7.2 | +2.75% | $+1.11 |
| 2026-12-27T01:51 | API3USDT | surge | TARGET | 0.5 | +2.75% | $+1.07 |
| 2026-12-27T00:47 | AIGENSYNUSDT | bottom | TARGET | 8.8 | +2.75% | $+1.07 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-27T02:23 | ZKCUSDT | bottom | 0.01832 | 0.01809 | -1.26% |
| 2026-12-27T07:19 | BEAMXUSDT | surge | 0.00345 | 0.003452 | +0.06% |
| 2026-12-27T09:29 | CRCLBUSDT | surge | 48.29 | 47.59 | -1.45% |
| 2026-12-27T12:03 | ALLOUSDT | surge | 0.1815 | 0.1773 | -2.31% |
| 2026-12-27T12:33 | LTCUSDT | surge | 42.65 | 41.57 | -2.53% |
| 2026-12-27T19:14 | BCHUSDT | surge | 189.2 | 185.6 | -1.90% |
| 2026-12-27T20:47 | PUMPUSDT | surge | 0.003417 | 0.003398 | -0.56% |
| 2026-12-27T21:48 | SOXLBUSDT | surge | 39.21 | 38.47 | -1.89% |
| 2026-12-27T22:55 | HOMEUSDT | surge | 0.00916 | 0.00915 | -0.11% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
