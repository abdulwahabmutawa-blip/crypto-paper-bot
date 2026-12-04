# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-04T13:56:45+00:00 · runs 7191 · equity **$498.04** (-50.20%) · cash $229.70 · open 5/10 · round trips 2365

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-501.61 · worst day $-50.94 · trades/day 26.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2026 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 339 | 45% | -0.36% | 40% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-04T13:54 | SOXLBUSDT | bottom | TARGET | 1.5 | +2.75% | $+1.24 |
| 2026-12-04T13:54 | QNTUSDT | bottom | TARGET | 1.5 | +2.75% | $+1.24 |
| 2026-12-04T12:44 | SUSDT | surge | TARGET | 0.2 | +2.75% | $+1.24 |
| 2026-12-04T12:44 | MEGAUSDT | surge | TARGET | 0.2 | +2.75% | $+1.24 |
| 2026-12-03T13:17 | YBUSDT | surge | STOP | 1.8 | -3.25% | $-1.51 |
| 2026-12-03T13:17 | FILUSDT | surge | STOP | 3.0 | -3.25% | $-1.54 |
| 2026-12-03T13:17 | ORDIUSDT | surge | STOP | 9.5 | -3.25% | $-1.56 |
| 2026-12-03T13:17 | SENTUSDT | surge | STOP | 9.2 | -3.25% | $-1.54 |
| 2026-12-03T13:17 | BOMEUSDT | surge | STOP | 10.5 | -3.25% | $-1.49 |
| 2026-12-03T13:17 | AMZNBUSDT | surge | STOP | 23.2 | -3.25% | $-1.49 |
| 2026-12-03T13:17 | LTCUSDT | bottom | STOP | 17.5 | -3.25% | $-1.49 |
| 2026-12-03T13:17 | PORTALUSDT | bottom | TARGET | 6.2 | +2.75% | $+1.26 |
| 2026-12-03T13:17 | TRUMPUSDT | bottom | STOP | 19.8 | -3.25% | $-1.49 |
| 2026-12-02T15:36 | NEIROUSDT | surge | STOP | 1.5 | -3.25% | $-1.56 |
| 2026-12-02T14:11 | PNUTUSDT | surge | TARGET | 1.5 | +2.75% | $+1.26 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-04T12:09 | SPCXBUSDT | bottom | 135.01 | 136.44 | +1.06% |
| 2026-12-04T12:44 | FFUSDT | surge | 0.09273 | 0.09113 | -1.73% |
| 2026-12-04T12:44 | SUSDT | surge | 0.02832 | 0.02831 | -0.04% |
| 2026-12-04T13:54 | HBARUSDT | bottom | 0.04849 | 0.04846 | -0.06% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
