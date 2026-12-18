# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-18T00:45:36+00:00 · runs 7808 · equity **$464.72** (-53.53%) · cash $0.00 · open 10/10 · round trips 2615

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-534.59 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2227 | 48% | -0.29% | 46% | 47% | 7% |
| bottom | 388 | 46% | -0.32% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-18T00:43 | BANKUSDT | surge | TARGET | 0.8 | +2.75% | $+1.14 |
| 2026-12-18T00:43 | AVNTUSDT | surge | TARGET | 9.5 | +2.75% | $+1.16 |
| 2026-12-17T23:51 | EIGENUSDT | surge | STOP | 2.5 | -3.25% | $-1.41 |
| 2026-12-17T23:51 | WLFIUSDT | surge | STOP | 8.5 | -3.25% | $-1.38 |
| 2026-12-17T23:34 | NBISBUSDT | surge | STOP | 5.0 | -3.25% | $-1.32 |
| 2026-12-17T22:06 | CRWVBUSDT | surge | STOP | 7.0 | -3.25% | $-1.36 |
| 2026-12-17T21:25 | DRAMBUSDT | surge | STOP | 0.0 | -3.25% | $-1.41 |
| 2026-12-17T21:07 | DRAMBUSDT | surge | TARGET | 5.2 | +2.75% | $+1.15 |
| 2026-12-17T21:07 | SKHYBUSDT | surge | TARGET | 5.8 | +2.75% | $+1.16 |
| 2026-12-17T18:27 | RKLBBUSDT | surge | STOP | 3.2 | -3.25% | $-1.36 |
| 2026-12-17T16:59 | MMTUSDT | surge | TARGET | 5.8 | +2.75% | $+1.20 |
| 2026-12-17T15:36 | DRAMBUSDT | surge | TARGET | 16.8 | +2.75% | $+1.12 |
| 2026-12-17T15:03 | WLFIUSDT | surge | TARGET | 5.0 | +2.75% | $+1.17 |
| 2026-12-17T15:03 | SKHYBUSDT | surge | TARGET | 16.2 | +2.75% | $+1.12 |
| 2026-12-17T15:03 | GOOGLBUSDT | surge | TARGET | 16.2 | +2.75% | $+1.12 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-17T06:54 | AAVEUSDT | surge | 93.03 | 92.38 | -0.70% |
| 2026-12-17T15:03 | TSLABUSDT | surge | 380.56 | 374.88 | -1.49% |
| 2026-12-17T16:59 | TQQQBUSDT | surge | 50.69 | 50.45 | -0.47% |
| 2026-12-17T21:25 | AEROUSDT | surge | 0.3586 | 0.3547 | -1.09% |
| 2026-12-17T22:06 | OGUSDT | surge | 1.624 | 1.606 | -1.11% |
| 2026-12-17T23:34 | ONEUSDT | surge | 0.000899 | 0.000903 | +0.44% |
| 2026-12-17T23:51 | RWUSDUSDT | bottom | 1.0001 | 1.0002 | +0.01% |
| 2026-12-18T00:43 | AVNTUSDT | surge | 0.0564 | 0.0575 | +1.95% |
| 2026-12-18T00:43 | BANKUSDT | surge | 0.0125 | 0.0126 | +0.80% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
