# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-14T16:03:04+00:00 · runs 7651 · equity **$471.62** (-52.84%) · cash $-0.00 · open 10/10 · round trips 2560

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-526.66 · worst day $-50.94 · trades/day 25.6

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2181 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 379 | 46% | -0.29% | 41% | 41% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-14T15:45 | TSTUSDT | surge | STOP | 0.2 | -3.25% | $-1.39 |
| 2026-12-14T14:55 | SQQQBUSDT | surge | STOP | 4.0 | -3.25% | $-1.41 |
| 2026-12-14T14:55 | SOXSBUSDT | surge | STOP | 12.2 | -3.25% | $-1.38 |
| 2026-12-14T13:49 | TAOUSDT | surge | TARGET | 0.5 | +2.75% | $+1.20 |
| 2026-12-14T13:00 | WLFIUSDT | surge | STOP | 1.5 | -3.25% | $-1.42 |
| 2026-12-14T12:28 | ERAUSDT | surge | TARGET | 0.0 | +2.75% | $+1.20 |
| 2026-12-14T11:06 | WLFIUSDT | surge | TARGET | 0.5 | +2.75% | $+1.19 |
| 2026-12-14T11:06 | TRUMPUSDT | surge | TARGET | 0.5 | +2.75% | $+1.19 |
| 2026-12-14T11:06 | FILUSDT | surge | TIME | 24.0 | -1.26% | $-0.54 |
| 2026-12-14T10:16 | TRUMPUSDT | surge | TARGET | 1.8 | +2.75% | $+1.20 |
| 2026-12-14T10:16 | TIAUSDT | surge | STOP | 4.5 | -3.25% | $-1.42 |
| 2026-12-14T10:16 | SPKUSDT | surge | STOP | 10.0 | -3.25% | $-1.42 |
| 2026-12-14T10:16 | BTTCUSDT | surge | TIME | 24.0 | -0.25% | $-0.11 |
| 2026-12-14T10:16 | HYPEUSDT | surge | TIME | 24.0 | -1.06% | $-0.47 |
| 2026-12-14T10:16 | UNIUSDT | surge | TIME | 24.0 | +0.27% | $+0.12 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-13T22:45 | RWUSDUSDT | bottom | 1.0001 | 1.0001 | +0.00% |
| 2026-12-14T10:16 | EWYBUSDT | bottom | 141.2 | 142.86 | +1.18% |
| 2026-12-14T10:16 | CRCLBUSDT | bottom | 44.73 | 44.68 | -0.11% |
| 2026-12-14T11:39 | HYPEUSDT | surge | 62.03 | 62.19 | +0.26% |
| 2026-12-14T13:49 | TAOUSDT | surge | 156.6 | 155.8 | -0.51% |
| 2026-12-14T15:28 | MUBUSDT | surge | 796.43 | 783.85 | -1.58% |
| 2026-12-14T15:28 | TQQQBUSDT | surge | 47.35 | 46.81 | -1.14% |
| 2026-12-14T15:28 | SOXLBUSDT | surge | 35.46 | 34.72 | -2.09% |
| 2026-12-14T15:45 | TSLABUSDT | surge | 365.61 | 365.47 | -0.04% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
