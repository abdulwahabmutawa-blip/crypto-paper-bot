# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-07T03:34:16+00:00 · runs 7361 · equity **$498.58** (-50.14%) · cash $0.00 · open 10/10 · round trips 2406

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-501.13 · worst day $-50.94 · trades/day 25.9

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2059 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 347 | 45% | -0.35% | 40% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-07T02:18 | MAGICUSDT | surge | TARGET | 0.0 | +2.75% | $+1.24 |
| 2026-12-07T02:18 | WLFIUSDT | bottom | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-07T02:01 | RWUSDUSDT | bottom | TIME | 24.0 | -0.24% | $-0.11 |
| 2026-12-07T01:43 | ANTBUSDT | bottom | TARGET | 0.0 | +2.75% | $+1.22 |
| 2026-12-07T01:26 | KORUBUSDT | bottom | STOP | 0.2 | -3.25% | $-1.45 |
| 2026-12-07T01:26 | NVDABUSDT | surge | STOP | 10.2 | -3.25% | $-1.52 |
| 2026-12-07T01:26 | BMNRBUSDT | surge | STOP | 11.8 | -3.25% | $-1.50 |
| 2026-12-07T01:26 | MUBUSDT | surge | STOP | 11.8 | -3.25% | $-1.50 |
| 2026-12-07T00:52 | SKHYBUSDT | surge | STOP | 11.2 | -3.25% | $-1.50 |
| 2026-12-07T00:17 | ESPUSDT | surge | TARGET | 1.2 | +2.75% | $+1.24 |
| 2026-12-06T22:51 | PHAUSDT | surge | STOP | 1.2 | -3.25% | $-1.52 |
| 2026-12-06T21:25 | ESPUSDT | surge | TARGET | 3.5 | +2.75% | $+1.23 |
| 2026-12-06T21:25 | AAVEUSDT | surge | TARGET | 7.2 | +2.75% | $+1.27 |
| 2026-12-06T17:44 | EIGENUSDT | surge | STOP | 4.0 | -3.25% | $-1.50 |
| 2026-12-06T14:46 | NVDABUSDT | surge | TARGET | 0.0 | +2.75% | $+1.23 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-06T13:17 | RENDERUSDT | surge | 1.07 | 1.067 | -0.28% |
| 2026-12-06T14:46 | QQQBUSDT | surge | 659.76 | 653.55 | -0.94% |
| 2026-12-06T21:25 | ALLOUSDT | surge | 0.098 | 0.0976 | -0.41% |
| 2026-12-07T00:17 | WUSDT | surge | 0.00801 | 0.00795 | -0.75% |
| 2026-12-07T01:26 | SPCXBUSDT | bottom | 131.14 | 132.17 | +0.79% |
| 2026-12-07T02:01 | MSTRBUSDT | surge | 63.83 | 64.56 | +1.14% |
| 2026-12-07T02:18 | ONEUSDT | surge | 0.000893 | 0.000877 | -1.79% |
| 2026-12-07T02:18 | ZKUSDT | bottom | 0.00597 | 0.00597 | +0.00% |
| 2026-12-07T02:35 | BOMEUSDT | surge | 0.0004242 | 0.0004314 | +1.70% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
