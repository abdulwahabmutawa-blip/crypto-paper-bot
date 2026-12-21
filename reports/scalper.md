# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-21T05:44:25+00:00 · runs 8094 · equity **$457.06** (-54.29%) · cash $0.00 · open 10/10 · round trips 2683

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-542.59 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2289 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 394 | 46% | -0.31% | 41% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-20T14:16 | 牛来USDT | surge | STOP | 0.5 | -3.25% | $-1.46 |
| 2026-12-20T14:16 | ALGOUSDT | surge | STOP | 3.0 | -3.25% | $-1.41 |
| 2026-12-20T14:16 | BEAMXUSDT | surge | STOP | 4.2 | -3.25% | $-1.39 |
| 2026-12-20T14:16 | LDOUSDT | surge | STOP | 13.0 | -3.25% | $-1.46 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-20T14:16 | ETCUSDT | surge | 5.08 | 4.96 | -2.36% |
| 2026-12-20T14:16 | NVDABUSDT | bottom | 139.5 | 142.73 | +2.32% |
| 2026-12-20T15:57 | LTCUSDT | surge | 43.8 | 42.71 | -2.49% |
| 2026-12-20T15:57 | TAOUSDT | bottom | 170.7 | 169.3 | -0.82% |
| 2026-12-20T16:14 | ALLOUSDT | surge | 0.1855 | 0.1851 | -0.22% |
| 2026-12-20T17:38 | NIGHTUSDT | surge | 0.04097 | 0.04064 | -0.81% |
| 2026-12-21T02:27 | GOOGLBUSDT | surge | 289.14 | 293.26 | +1.42% |
| 2026-12-21T03:14 | NBISBUSDT | surge | 106.9 | 108.75 | +1.73% |
| 2026-12-21T03:30 | EWYBUSDT | surge | 126.8 | 127.68 | +0.69% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
