# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-21T07:42:00+00:00 · runs 8101 · equity **$458.75** (-54.13%) · cash $0.00 · open 10/10 · round trips 2687

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-540.42 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2292 | 49% | -0.29% | 46% | 47% | 8% |
| bottom | 395 | 46% | -0.30% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-21T07:23 | ZKUSDT | surge | TARGET | 0.2 | +2.75% | $+1.20 |
| 2026-12-21T07:06 | LTCUSDT | surge | STOP | 15.0 | -3.25% | $-1.36 |
| 2026-12-21T06:49 | ALLOUSDT | surge | TARGET | 14.5 | +2.75% | $+1.16 |
| 2026-12-21T06:49 | NVDABUSDT | bottom | TARGET | 16.2 | +2.75% | $+1.17 |
| 2026-12-21T03:30 | TRXUSDT | bottom | TIME | 24.0 | -0.89% | $-0.35 |
| 2026-12-21T03:14 | SOXSBUSDT | surge | STOP | 4.0 | -3.25% | $-1.28 |
| 2026-12-21T01:40 | 牛来USDT | surge | STOP | 3.2 | -3.25% | $-1.33 |
| 2026-12-20T22:56 | QNTUSDT | surge | TIME | 24.0 | -2.45% | $-0.99 |
| 2026-12-20T22:06 | LUNCUSDT | surge | STOP | 5.2 | -3.25% | $-1.37 |
| 2026-12-20T17:38 | STRKUSDT | surge | TARGET | 1.2 | +2.75% | $+1.16 |
| 2026-12-20T16:14 | STRKUSDT | surge | TARGET | 4.8 | +2.75% | $+1.19 |
| 2026-12-20T16:14 | INJUSDT | surge | STOP | 15.8 | -3.25% | $-1.35 |
| 2026-12-20T15:23 | MAGICUSDT | surge | STOP | 0.8 | -3.25% | $-1.39 |
| 2026-12-20T14:50 | ONDOUSDT | bottom | STOP | 0.2 | -3.25% | $-1.39 |
| 2026-12-20T14:16 | MARSCOINUSDT | surge | STOP | 0.5 | -3.25% | $-1.46 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-20T14:16 | ETCUSDT | surge | 5.08 | 4.93 | -2.95% |
| 2026-12-20T15:57 | TAOUSDT | bottom | 170.7 | 170.2 | -0.29% |
| 2026-12-20T17:38 | NIGHTUSDT | surge | 0.04097 | 0.04004 | -2.27% |
| 2026-12-21T02:27 | GOOGLBUSDT | surge | 289.14 | 292.17 | +1.05% |
| 2026-12-21T03:14 | NBISBUSDT | surge | 106.9 | 109.7 | +2.62% |
| 2026-12-21T03:30 | EWYBUSDT | surge | 126.8 | 127.85 | +0.83% |
| 2026-12-21T06:49 | ORCLBUSDT | surge | 124.1 | 124.97 | +0.70% |
| 2026-12-21T07:06 | MUBUSDT | surge | 814.85 | 815.25 | +0.05% |
| 2026-12-21T07:23 | MINIMAXBUSDT | surge | 32.05 | 31.67 | -1.19% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
