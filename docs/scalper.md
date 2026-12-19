# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-19T07:52:20+00:00 · runs 7921 · equity **$469.60** (-53.04%) · cash $0.00 · open 10/10 · round trips 2629

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-531.43 · worst day $-50.94 · trades/day 25.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2239 | 49% | -0.28% | 46% | 47% | 8% |
| bottom | 390 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-18T07:12 | AAVEUSDT | surge | TIME | 24.0 | -1.50% | $-0.64 |
| 2026-12-18T04:17 | STXUSDT | surge | TARGET | 1.2 | +2.75% | $+1.14 |
| 2026-12-18T02:45 | BANKUSDT | surge | STOP | 1.8 | -3.25% | $-1.40 |
| 2026-12-18T00:43 | BANKUSDT | surge | TARGET | 0.8 | +2.75% | $+1.14 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-18T14:44 | BEAMXUSDT | surge | 0.003649 | 0.003548 | -2.77% |
| 2026-12-18T15:23 | TSLABUSDT | surge | 388.85 | 394.12 | +1.36% |
| 2026-12-18T16:13 | SPYBUSDT | surge | 725.19 | 729.61 | +0.61% |
| 2026-12-18T16:47 | NBISBUSDT | surge | 105.28 | 106.24 | +0.91% |
| 2026-12-18T21:58 | QNTBUSDT | surge | 67.62 | 67.05 | -0.84% |
| 2026-12-18T22:15 | CRWVBUSDT | surge | 55.99 | 56.29 | +0.54% |
| 2026-12-19T00:00 | ANTBUSDT | surge | 153.2 | 155.06 | +1.21% |
| 2026-12-19T00:52 | SPCXBUSDT | surge | 154.71 | 156.72 | +1.30% |
| 2026-12-19T07:33 | NIGHTUSDT | surge | 0.03945 | 0.03943 | -0.05% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
