# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-14T12:13:11+00:00 · runs 7637 · equity **$474.87** (-52.51%) · cash $43.57 · open 9/10 · round trips 2554

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-523.47 · worst day $-50.94 · trades/day 25.5

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2175 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 379 | 46% | -0.29% | 41% | 41% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-14T11:06 | WLFIUSDT | surge | TARGET | 0.5 | +2.75% | $+1.19 |
| 2026-12-14T11:06 | TRUMPUSDT | surge | TARGET | 0.5 | +2.75% | $+1.19 |
| 2026-12-14T11:06 | FILUSDT | surge | TIME | 24.0 | -1.26% | $-0.54 |
| 2026-12-14T10:16 | TRUMPUSDT | surge | TARGET | 1.8 | +2.75% | $+1.20 |
| 2026-12-14T10:16 | TIAUSDT | surge | STOP | 4.5 | -3.25% | $-1.42 |
| 2026-12-14T10:16 | SPKUSDT | surge | STOP | 10.0 | -3.25% | $-1.42 |
| 2026-12-14T10:16 | BTTCUSDT | surge | TIME | 24.0 | -0.25% | $-0.11 |
| 2026-12-14T10:16 | HYPEUSDT | surge | TIME | 24.0 | -1.06% | $-0.47 |
| 2026-12-14T10:16 | UNIUSDT | surge | TIME | 24.0 | +0.27% | $+0.12 |
| 2026-12-14T04:26 | BARDUSDT | bottom | TARGET | 1.8 | +2.75% | $+1.17 |
| 2026-12-14T02:48 | INITUSDT | bottom | TARGET | 0.0 | +2.75% | $+1.17 |
| 2026-12-14T02:31 | JUVUSDT | bottom | TARGET | 14.8 | +2.75% | $+1.14 |
| 2026-12-14T02:15 | CKBUSDT | bottom | TARGET | 1.8 | +2.75% | $+1.13 |
| 2026-12-14T01:59 | SOXLBUSDT | surge | STOP | 19.0 | -3.25% | $-1.43 |
| 2026-12-14T00:22 | TNSRUSDT | bottom | STOP | 0.0 | -3.25% | $-1.38 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-13T22:45 | RWUSDUSDT | bottom | 1.0001 | 1.0001 | +0.00% |
| 2026-12-14T02:15 | SOXSBUSDT | surge | 49.32 | 49.2 | -0.24% |
| 2026-12-14T10:16 | EWYBUSDT | bottom | 141.2 | 141.44 | +0.17% |
| 2026-12-14T10:16 | CRCLBUSDT | bottom | 44.73 | 44.56 | -0.38% |
| 2026-12-14T10:33 | SQQQBUSDT | surge | 47.82 | 47.38 | -0.92% |
| 2026-12-14T11:22 | WLFIUSDT | surge | 0.0069 | 0.0067 | -2.90% |
| 2026-12-14T11:39 | HYPEUSDT | surge | 62.03 | 61.79 | -0.39% |
| 2026-12-14T12:11 | ERAUSDT | surge | 0.048 | 0.0484 | +0.83% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
