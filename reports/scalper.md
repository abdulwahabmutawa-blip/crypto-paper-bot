# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-31T00:51:46+00:00 · runs 8899 · equity **$444.46** (-55.55%) · cash $0.00 · open 10/10 · round trips 2943

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-558.72 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2517 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 426 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-31T00:50 | MSTRBUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |
| 2026-12-31T00:33 | MUBARAKUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |
| 2026-12-30T23:11 | WLFIUSDT | surge | STOP | 4.5 | -3.25% | $-1.28 |
| 2026-12-30T23:11 | DASHUSDT | surge | TARGET | 6.5 | +2.75% | $+1.14 |
| 2026-12-30T23:11 | UNIUSDT | surge | STOP | 2.0 | -3.25% | $-1.36 |
| 2026-12-30T23:11 | ARUSDT | surge | STOP | 3.5 | -3.25% | $-1.36 |
| 2026-12-30T23:11 | OPUSDT | surge | STOP | 5.0 | -3.25% | $-1.26 |
| 2026-12-30T23:11 | LINEAUSDT | surge | TARGET | 9.2 | +2.75% | $+1.14 |
| 2026-12-30T23:11 | TIAUSDT | surge | STOP | 11.8 | -3.25% | $-1.31 |
| 2026-12-30T23:11 | KORUBUSDT | bottom | STOP | 22.5 | -3.25% | $-1.18 |
| 2026-12-30T16:37 | MAVUSDT | surge | STOP | 0.5 | -3.25% | $-1.32 |
| 2026-12-30T16:21 | XPLUSDT | surge | STOP | 1.5 | -3.25% | $-1.39 |
| 2026-12-30T16:04 | WLFIUSDT | surge | TARGET | 0.0 | +2.75% | $+1.12 |
| 2026-12-30T15:47 | WLFIUSDT | surge | TARGET | 1.0 | +2.75% | $+1.17 |
| 2026-12-30T15:47 | SPCXBUSDT | surge | STOP | 21.8 | -3.25% | $-1.26 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-30T07:42 | GIGGLEUSDT | surge | 18.29 | 18.46 | +0.93% |
| 2026-12-30T23:11 | POLUSDT | surge | 0.05686 | 0.05809 | +2.16% |
| 2026-12-30T23:11 | EDENUSDT | bottom | 0.04832 | 0.04888 | +1.16% |
| 2026-12-30T23:11 | SNDKBUSDT | bottom | 85.59 | 85.61 | +0.02% |
| 2026-12-30T23:11 | NVDABUSDT | bottom | 136.25 | 136.39 | +0.10% |
| 2026-12-30T23:28 | PORTALUSDT | surge | 0.01584 | 0.01617 | +2.08% |
| 2026-12-30T23:28 | EIGENUSDT | surge | 0.0675 | 0.0685 | +1.48% |
| 2026-12-31T00:33 | BMNRBUSDT | surge | 13.15 | 13.17 | +0.15% |
| 2026-12-31T00:50 | PEPEUSDT | surge | 4.05e-06 | 4.05e-06 | +0.00% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
