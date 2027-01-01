# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2027-01-01T12:12:14+00:00 · runs 9025 · equity **$433.38** (-56.66%) · cash $155.05 · open 6/10 · round trips 2973

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-568.27 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2542 | 49% | -0.29% | 46% | 47% | 8% |
| bottom | 431 | 47% | -0.27% | 40% | 40% | 20% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2027-01-01T10:46 | AEROUSDT | bottom | TARGET | 11.2 | +2.75% | $+1.06 |
| 2027-01-01T07:14 | WINUSDT | surge | STOP | 7.8 | -3.25% | $-1.25 |
| 2027-01-01T02:49 | BANKUSDT | surge | TARGET | 3.5 | +2.75% | $+1.06 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-31T16:27 | ANTBUSDT | bottom | 144.13 | 142.97 | -0.80% |
| 2026-12-31T19:59 | SPCXBUSDT | surge | 151.62 | 153.72 | +1.39% |
| 2026-12-31T20:17 | TSLABUSDT | surge | 390.45 | 394.65 | +1.08% |
| 2026-12-31T20:17 | HYPEUSDT | surge | 70.72 | 71.82 | +1.56% |
| 2026-12-31T23:19 | DASHUSDT | bottom | 33.34 | 33.71 | +1.11% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
