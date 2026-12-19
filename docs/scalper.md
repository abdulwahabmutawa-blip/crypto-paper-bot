# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-19T15:03:44+00:00 · runs 7947 · equity **$471.69** (-52.83%) · cash $0.00 · open 10/10 · round trips 2633

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-531.89 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2243 | 49% | -0.28% | 46% | 47% | 8% |
| bottom | 390 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-19T14:44 | RESOLVUSDT | surge | TARGET | 0.0 | +2.75% | $+1.04 |
| 2026-12-19T14:27 | NIGHTUSDT | surge | STOP | 6.5 | -3.25% | $-1.27 |
| 2026-12-19T09:58 | WLFIUSDT | surge | TARGET | 1.8 | +2.75% | $+1.08 |
| 2026-12-19T08:13 | BEAMXUSDT | surge | STOP | 17.2 | -3.25% | $-1.32 |
| 2026-12-19T07:33 | WLFIUSDT | surge | TARGET | 22.2 | +2.75% | $+1.04 |
| 2026-12-19T00:52 | AVNTUSDT | surge | TIME | 24.0 | +0.10% | $+0.04 |
| 2026-12-19T00:00 | RWUSDUSDT | bottom | TIME | 24.0 | -0.26% | $-0.11 |
| 2026-12-18T22:15 | OGUSDT | surge | TIME | 24.0 | -0.56% | $-0.23 |
| 2026-12-18T21:58 | CRCLBUSDT | surge | TARGET | 6.5 | +2.75% | $+1.20 |
| 2026-12-18T16:47 | BNBUSDT | bottom | TARGET | 9.5 | +2.75% | $+1.17 |
| 2026-12-18T16:13 | TQQQBUSDT | surge | TARGET | 23.0 | +2.75% | $+1.23 |
| 2026-12-18T15:06 | STXUSDT | surge | TARGET | 10.5 | +2.75% | $+1.18 |
| 2026-12-18T15:06 | TSLABUSDT | surge | TARGET | 23.8 | +2.75% | $+1.16 |
| 2026-12-18T14:28 | AEROUSDT | surge | STOP | 16.8 | -3.25% | $-1.36 |
| 2026-12-18T09:01 | ONEUSDT | surge | STOP | 9.2 | -3.25% | $-1.27 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-18T15:23 | TSLABUSDT | surge | 388.85 | 394.45 | +1.44% |
| 2026-12-18T16:13 | SPYBUSDT | surge | 725.19 | 729.54 | +0.60% |
| 2026-12-18T16:47 | NBISBUSDT | surge | 105.28 | 106.18 | +0.85% |
| 2026-12-18T21:58 | QNTBUSDT | surge | 67.62 | 67.52 | -0.15% |
| 2026-12-18T22:15 | CRWVBUSDT | surge | 55.99 | 56.33 | +0.61% |
| 2026-12-19T00:00 | ANTBUSDT | surge | 153.2 | 153.48 | +0.18% |
| 2026-12-19T00:52 | SPCXBUSDT | surge | 154.71 | 156.82 | +1.36% |
| 2026-12-19T09:58 | WLFIUSDT | surge | 0.0071 | 0.0073 | +2.82% |
| 2026-12-19T14:44 | MAGICUSDT | surge | 0.0809 | 0.0816 | +0.87% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
