# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-17T09:15:31+00:00 · runs 7753 · equity **$459.49** (-54.05%) · cash $-0.00 · open 10/10 · round trips 2594

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-543.52 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2206 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 388 | 46% | -0.32% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-17T08:56 | NVDABUSDT | surge | TARGET | 10.0 | +2.75% | $+1.12 |
| 2026-12-17T06:54 | AAVEUSDT | surge | TARGET | 2.8 | +2.75% | $+1.15 |
| 2026-12-17T03:54 | ZROUSDT | surge | TARGET | 5.0 | +2.75% | $+1.12 |
| 2026-12-16T19:12 | DRAMBUSDT | surge | TARGET | 14.5 | +2.75% | $+1.13 |
| 2026-12-16T16:21 | SPCXBUSDT | surge | STOP | 11.8 | -3.25% | $-1.33 |
| 2026-12-16T15:30 | XLMUSDT | bottom | STOP | 11.2 | -3.25% | $-1.33 |
| 2026-12-16T14:55 | PROMUSDT | surge | TARGET | 1.8 | +2.75% | $+1.13 |
| 2026-12-16T14:55 | TRUMPUSDT | surge | TARGET | 3.0 | +2.75% | $+1.10 |
| 2026-12-16T14:55 | SENTUSDT | surge | STOP | 3.0 | -3.25% | $-1.38 |
| 2026-12-16T14:55 | REUSDT | surge | STOP | 3.2 | -3.25% | $-1.30 |
| 2026-12-16T14:55 | CFGUSDT | bottom | STOP | 5.8 | -3.25% | $-1.37 |
| 2026-12-16T14:55 | 币安人生USDT | surge | TIME | 24.0 | -1.00% | $-0.42 |
| 2026-12-16T08:49 | APEUSDT | surge | STOP | 3.8 | -3.25% | $-1.37 |
| 2026-12-16T07:06 | MEGAUSDT | surge | STOP | 3.2 | -3.25% | $-1.34 |
| 2026-12-16T06:49 | ATUSDT | bottom | TARGET | 3.0 | +2.75% | $+1.14 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-16T22:36 | CBRSBUSDT | surge | 127.96 | 129.71 | +1.37% |
| 2026-12-16T22:36 | AVGOBUSDT | surge | 365.38 | 365.84 | +0.13% |
| 2026-12-16T22:36 | GOOGLBUSDT | surge | 267.16 | 271.56 | +1.65% |
| 2026-12-16T22:36 | DRAMBUSDT | surge | 41.79 | 42.19 | +0.96% |
| 2026-12-16T22:36 | SKHYBUSDT | surge | 129.63 | 129.81 | +0.14% |
| 2026-12-16T22:36 | AMDBUSDT | surge | 459.01 | 470.22 | +2.44% |
| 2026-12-16T22:36 | INTCBUSDT | surge | 54.19 | 55.2 | +1.86% |
| 2026-12-17T06:54 | AAVEUSDT | surge | 93.03 | 91.74 | -1.39% |
| 2026-12-17T08:56 | KAVAUSDT | surge | 0.02362 | 0.02369 | +0.30% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
