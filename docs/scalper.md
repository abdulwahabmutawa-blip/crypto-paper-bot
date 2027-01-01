# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2027-01-01T01:41:41+00:00 · runs 8989 · equity **$429.59** (-57.04%) · cash $38.58 · open 9/10 · round trips 2970

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-569.14 · worst day $-50.94 · trades/day 25.4

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2540 | 49% | -0.29% | 46% | 47% | 8% |
| bottom | 430 | 47% | -0.28% | 40% | 40% | 20% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-31T23:19 | NVDABUSDT | bottom | TIME | 24.0 | -1.18% | $-0.46 |
| 2026-12-31T23:19 | SNDKBUSDT | bottom | TIME | 24.0 | -2.46% | $-0.97 |
| 2026-12-31T23:01 | WINUSDT | surge | TARGET | 11.8 | +2.75% | $+1.07 |
| 2026-12-31T22:44 | CHIPUSDT | surge | TARGET | 2.8 | +2.75% | $+1.04 |
| 2026-12-31T21:10 | SOXSBUSDT | surge | STOP | 3.0 | -3.25% | $-1.23 |
| 2026-12-31T19:59 | TSTUSDT | surge | TARGET | 0.0 | +2.75% | $+1.04 |
| 2026-12-31T17:55 | SOXSBUSDT | surge | TARGET | 1.8 | +2.75% | $+1.03 |
| 2026-12-31T16:45 | KMNOUSDT | surge | STOP | 1.8 | -3.25% | $-1.24 |
| 2026-12-31T16:27 | ALGOUSDT | bottom | STOP | 1.2 | -3.25% | $-1.24 |
| 2026-12-31T16:27 | BMNRBUSDT | surge | STOP | 15.5 | -3.25% | $-1.32 |
| 2026-12-31T16:05 | COWUSDT | surge | STOP | 0.5 | -3.25% | $-1.24 |
| 2026-12-31T15:48 | SOLUSDT | surge | STOP | 0.8 | -3.25% | $-1.24 |
| 2026-12-31T15:32 | ZKUSDT | surge | STOP | 8.2 | -3.25% | $-1.27 |
| 2026-12-31T14:59 | ATOMUSDT | surge | STOP | 6.5 | -3.25% | $-1.27 |
| 2026-12-31T14:59 | SEIUSDT | surge | STOP | 7.0 | -3.25% | $-1.24 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-31T16:27 | ANTBUSDT | bottom | 144.13 | 143.05 | -0.75% |
| 2026-12-31T19:59 | SPCXBUSDT | surge | 151.62 | 153.02 | +0.92% |
| 2026-12-31T20:17 | TSLABUSDT | surge | 390.45 | 390.88 | +0.11% |
| 2026-12-31T20:17 | HYPEUSDT | surge | 70.72 | 69.83 | -1.26% |
| 2026-12-31T23:01 | BANKUSDT | surge | 0.0165 | 0.0162 | -1.82% |
| 2026-12-31T23:19 | WINUSDT | surge | 8.327e-05 | 8.407e-05 | +0.96% |
| 2026-12-31T23:19 | DASHUSDT | bottom | 33.34 | 33.15 | -0.57% |
| 2026-12-31T23:19 | AEROUSDT | bottom | 0.3951 | 0.3914 | -0.94% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
