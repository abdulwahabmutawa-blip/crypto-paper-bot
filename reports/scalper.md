# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-17T12:21:49+00:00 · runs 7765 · equity **$463.49** (-53.65%) · cash $0.00 · open 10/10 · round trips 2597

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-540.07 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2209 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 388 | 46% | -0.32% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-17T10:58 | MMTUSDT | surge | TARGET | 1.0 | +2.75% | $+1.17 |
| 2026-12-17T09:48 | KAVAUSDT | surge | TARGET | 0.8 | +2.75% | $+1.15 |
| 2026-12-17T09:48 | AMDBUSDT | surge | TARGET | 11.0 | +2.75% | $+1.12 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-16T22:36 | CBRSBUSDT | surge | 127.96 | 128.96 | +0.78% |
| 2026-12-16T22:36 | AVGOBUSDT | surge | 365.38 | 368.89 | +0.96% |
| 2026-12-16T22:36 | GOOGLBUSDT | surge | 267.16 | 272.14 | +1.86% |
| 2026-12-16T22:36 | DRAMBUSDT | surge | 41.79 | 42.38 | +1.41% |
| 2026-12-16T22:36 | SKHYBUSDT | surge | 129.63 | 131.83 | +1.70% |
| 2026-12-16T22:36 | INTCBUSDT | surge | 54.19 | 55.31 | +2.07% |
| 2026-12-17T06:54 | AAVEUSDT | surge | 93.03 | 92.44 | -0.63% |
| 2026-12-17T09:48 | WLFIUSDT | surge | 0.0064 | 0.0064 | +0.00% |
| 2026-12-17T10:58 | MMTUSDT | surge | 0.1195 | 0.1202 | +0.59% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
