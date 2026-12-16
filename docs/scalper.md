# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-16T23:14:12+00:00 · runs 7718 · equity **$454.18** (-54.58%) · cash $0.00 · open 10/10 · round trips 2591

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.31%/trade · realized $-546.91 · worst day $-50.94 · trades/day 25.4

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2203 | 48% | -0.31% | 46% | 47% | 8% |
| bottom | 388 | 46% | -0.32% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-16T06:14 | TIAUSDT | surge | STOP | 2.5 | -3.25% | $-1.34 |
| 2026-12-16T04:49 | MEMEUSDT | bottom | TARGET | 0.2 | +2.75% | $+1.13 |
| 2026-12-16T04:49 | APEUSDT | surge | TARGET | 1.0 | +2.75% | $+1.14 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-16T22:36 | CBRSBUSDT | surge | 127.96 | 128.33 | +0.29% |
| 2026-12-16T22:36 | AVGOBUSDT | surge | 365.38 | 366.38 | +0.27% |
| 2026-12-16T22:36 | GOOGLBUSDT | surge | 267.16 | 267.31 | +0.06% |
| 2026-12-16T22:36 | DRAMBUSDT | surge | 41.79 | 41.93 | +0.34% |
| 2026-12-16T22:36 | SKHYBUSDT | surge | 129.63 | 129.56 | -0.05% |
| 2026-12-16T22:36 | AMDBUSDT | surge | 459.01 | 459.68 | +0.15% |
| 2026-12-16T22:36 | ZROUSDT | surge | 0.647 | 0.651 | +0.62% |
| 2026-12-16T22:36 | NVDABUSDT | surge | 124.79 | 125.88 | +0.87% |
| 2026-12-16T22:36 | INTCBUSDT | surge | 54.19 | 54.27 | +0.15% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
