# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-02T14:12:54+00:00 · runs 7140 · equity **$506.55** (-49.35%) · cash $0.00 · open 10/10 · round trips 2351

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-494.19 · worst day $-50.94 · trades/day 26.4

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2017 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 334 | 45% | -0.37% | 40% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-02T14:11 | PNUTUSDT | surge | TARGET | 1.5 | +2.75% | $+1.26 |
| 2026-12-02T13:54 | YBUSDT | surge | TARGET | 0.0 | +2.75% | $+1.30 |
| 2026-12-02T13:54 | REZUSDT | surge | TARGET | 1.2 | +2.75% | $+1.26 |
| 2026-12-02T13:37 | YBUSDT | surge | TARGET | 1.0 | +2.75% | $+1.26 |
| 2026-12-02T13:37 | SENTUSDT | surge | TARGET | 1.0 | +2.75% | $+1.26 |
| 2026-12-02T12:28 | YBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.26 |
| 2026-12-02T11:02 | NVDABUSDT | surge | STOP | 14.5 | -3.25% | $-1.51 |
| 2026-12-02T11:02 | INTCBUSDT | surge | TARGET | 7.8 | +2.75% | $+1.28 |
| 2026-12-02T11:02 | GRAMUSDT | surge | STOP | 11.0 | -3.25% | $-1.51 |
| 2026-12-02T11:02 | STXUSDT | surge | STOP | 8.8 | -3.25% | $-1.51 |
| 2026-12-02T11:02 | COINBUSDT | surge | STOP | 10.2 | -3.25% | $-1.51 |
| 2026-12-02T11:02 | ORCAUSDT | surge | STOP | 19.8 | -3.25% | $-1.54 |
| 2026-12-02T11:02 | FILUSDT | surge | STOP | 20.0 | -3.25% | $-1.53 |
| 2026-12-02T11:02 | NEOUSDT | surge | STOP | 21.2 | -3.25% | $-1.54 |
| 2026-12-02T11:02 | EWYBUSDT | surge | TIME | 24.0 | +0.92% | $+0.43 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-02T11:54 | TRUMPUSDT | bottom | 0.782 | 0.791 | +1.15% |
| 2026-12-02T11:54 | PORTALUSDT | bottom | 0.01232 | 0.01253 | +1.70% |
| 2026-12-02T11:54 | LTCUSDT | bottom | 42.38 | 42.46 | +0.19% |
| 2026-12-02T12:28 | AMZNBUSDT | surge | 266.52 | 265.94 | -0.22% |
| 2026-12-02T12:45 | BOMEUSDT | surge | 0.0005193 | 0.0005166 | -0.52% |
| 2026-12-02T13:37 | SENTUSDT | surge | 0.02701 | 0.02686 | -0.56% |
| 2026-12-02T13:54 | ORDIUSDT | surge | 2.697 | 2.705 | +0.30% |
| 2026-12-02T13:54 | NEIROUSDT | surge | 5.11e-05 | 5.159e-05 | +0.96% |
| 2026-12-02T14:11 | FILUSDT | surge | 0.5421 | 0.5346 | -1.38% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
