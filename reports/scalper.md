# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-17T14:48:39+00:00 · runs 7774 · equity **$466.14** (-53.39%) · cash $0.00 · open 10/10 · round trips 2599

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-537.83 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2211 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 388 | 46% | -0.32% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-17T14:47 | INTCBUSDT | surge | TARGET | 16.0 | +2.75% | $+1.12 |
| 2026-12-17T14:47 | CBRSBUSDT | surge | TARGET | 16.0 | +2.75% | $+1.12 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-16T22:36 | AVGOBUSDT | surge | 365.38 | 376.25 | +2.97% |
| 2026-12-16T22:36 | GOOGLBUSDT | surge | 267.16 | 275 | +2.93% |
| 2026-12-16T22:36 | DRAMBUSDT | surge | 41.79 | 42.64 | +2.03% |
| 2026-12-16T22:36 | SKHYBUSDT | surge | 129.63 | 132.31 | +2.07% |
| 2026-12-17T06:54 | AAVEUSDT | surge | 93.03 | 92.47 | -0.60% |
| 2026-12-17T09:48 | WLFIUSDT | surge | 0.0064 | 0.0065 | +1.56% |
| 2026-12-17T10:58 | MMTUSDT | surge | 0.1195 | 0.1191 | -0.33% |
| 2026-12-17T14:47 | RKLBBUSDT | surge | 56.84 | 56.71 | -0.23% |
| 2026-12-17T14:47 | CRWVBUSDT | surge | 51.63 | 51.29 | -0.66% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
