# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-11-29T06:41:25+00:00 · runs 6991 · equity **$486.28** (-51.37%) · cash $0.00 · open 10/10 · round trips 2281

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.32%/trade · realized $-511.29 · worst day $-50.94 · trades/day 26.5

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1958 | 48% | -0.30% | 46% | 47% | 7% |
| bottom | 323 | 44% | -0.42% | 38% | 43% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-11-29T06:24 | KORUBUSDT | surge | TARGET | 3.2 | +2.75% | $+1.23 |
| 2026-11-29T06:09 | LINKUSDT | bottom | TARGET | 4.5 | +2.75% | $+1.23 |
| 2026-11-29T04:19 | ONDOUSDT | surge | STOP | 3.8 | -3.25% | $-1.43 |
| 2026-11-29T01:22 | TLMUSDT | bottom | TARGET | 10.5 | +2.75% | $+1.25 |
| 2026-11-28T19:43 | ANTBUSDT | surge | TIME | 24.0 | +0.06% | $+0.03 |
| 2026-11-28T19:27 | MUBUSDT | surge | TIME | 24.0 | -0.60% | $-0.26 |
| 2026-11-28T18:40 | DRAMBUSDT | surge | TIME | 24.0 | -0.99% | $-0.46 |
| 2026-11-28T18:08 | YBUSDT | surge | STOP | 0.8 | -3.25% | $-1.43 |
| 2026-11-28T15:59 | ATMUSDT | surge | STOP | 0.0 | -3.25% | $-1.45 |
| 2026-11-28T15:43 | NIGHTUSDT | surge | STOP | 0.8 | -3.25% | $-1.48 |
| 2026-11-28T15:43 | TSLABUSDT | surge | TIME | 24.0 | +1.17% | $+0.52 |
| 2026-11-28T14:55 | OPGUSDT | surge | STOP | 0.0 | -3.25% | $-1.48 |
| 2026-11-28T09:22 | NIGHTUSDT | surge | TARGET | 13.8 | +2.75% | $+1.22 |
| 2026-11-28T08:17 | RENDERUSDT | surge | STOP | 13.8 | -3.25% | $-1.49 |
| 2026-11-28T04:40 | SPCXBUSDT | surge | TIME | 24.0 | -0.83% | $-0.38 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-28T14:39 | DODOUSDT | surge | 0.04201 | 0.04152 | -1.17% |
| 2026-11-28T14:39 | HBARUSDT | bottom | 0.05271 | 0.05194 | -1.46% |
| 2026-11-28T14:55 | PEPEUSDT | bottom | 3.4e-06 | 3.36e-06 | -1.18% |
| 2026-11-28T18:55 | BCHUSDT | surge | 209.9 | 209.2 | -0.33% |
| 2026-11-29T04:19 | SKHYBUSDT | surge | 120.53 | 121.43 | +0.75% |
| 2026-11-29T04:19 | SOXLBUSDT | surge | 36.76 | 37.25 | +1.33% |
| 2026-11-29T05:06 | NIGHTUSDT | surge | 0.05679 | 0.05569 | -1.94% |
| 2026-11-29T06:09 | LINKUSDT | surge | 9.287 | 9.235 | -0.56% |
| 2026-11-29T06:24 | ESPUSDT | surge | 0.07271 | 0.07212 | -0.81% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
