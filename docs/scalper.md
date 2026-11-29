# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-11-29T14:09:29+00:00 · runs 7012 · equity **$490.43** (-50.96%) · cash $0.00 · open 10/10 · round trips 2291

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.32%/trade · realized $-512.60 · worst day $-50.94 · trades/day 26.6

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1965 | 48% | -0.30% | 46% | 47% | 7% |
| bottom | 326 | 44% | -0.43% | 38% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-11-29T13:34 | MEGAUSDT | surge | TARGET | 2.2 | +2.75% | $+1.17 |
| 2026-11-29T13:34 | ONDOUSDT | bottom | TARGET | 4.8 | +2.75% | $+1.19 |
| 2026-11-29T13:34 | KORUBUSDT | surge | TARGET | 6.2 | +2.75% | $+1.22 |
| 2026-11-29T13:00 | SOXLBUSDT | surge | TARGET | 8.5 | +2.75% | $+1.21 |
| 2026-11-29T11:01 | BCHUSDT | surge | STOP | 15.5 | -3.25% | $-1.43 |
| 2026-11-29T08:44 | PEPEUSDT | bottom | STOP | 17.5 | -3.25% | $-1.43 |
| 2026-11-29T08:44 | HBARUSDT | bottom | STOP | 17.8 | -3.25% | $-1.48 |
| 2026-11-29T08:13 | NIGHTUSDT | surge | TARGET | 2.8 | +2.75% | $+1.21 |
| 2026-11-29T07:42 | DODOUSDT | surge | STOP | 16.8 | -3.25% | $-1.48 |
| 2026-11-29T07:11 | ESPUSDT | surge | STOP | 0.5 | -3.25% | $-1.49 |
| 2026-11-29T06:24 | KORUBUSDT | surge | TARGET | 3.2 | +2.75% | $+1.23 |
| 2026-11-29T06:09 | LINKUSDT | bottom | TARGET | 4.5 | +2.75% | $+1.23 |
| 2026-11-29T04:19 | ONDOUSDT | surge | STOP | 3.8 | -3.25% | $-1.43 |
| 2026-11-29T01:22 | TLMUSDT | bottom | TARGET | 10.5 | +2.75% | $+1.25 |
| 2026-11-28T19:43 | ANTBUSDT | surge | TIME | 24.0 | +0.06% | $+0.03 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-29T04:19 | SKHYBUSDT | surge | 120.53 | 123.45 | +2.42% |
| 2026-11-29T06:09 | LINKUSDT | surge | 9.287 | 9.283 | -0.04% |
| 2026-11-29T07:42 | NVDABUSDT | surge | 150.32 | 151.31 | +0.66% |
| 2026-11-29T08:13 | WIFUSDT | bottom | 0.1323 | 0.1353 | +2.27% |
| 2026-11-29T08:44 | GRAMUSDT | bottom | 0.943 | 0.966 | +2.44% |
| 2026-11-29T13:00 | MUBUSDT | surge | 658.68 | 661.71 | +0.46% |
| 2026-11-29T13:34 | EWYBUSDT | surge | 139.27 | 139.24 | -0.02% |
| 2026-11-29T13:34 | SOXLBUSDT | surge | 38.09 | 37.87 | -0.58% |
| 2026-11-29T13:34 | SNDKBUSDT | surge | 89.4 | 88.75 | -0.73% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
