# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-15T13:12:47+00:00 · runs 7672 · equity **$463.32** (-53.67%) · cash $41.99 · open 9/10 · round trips 2568

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-536.59 · worst day $-50.94 · trades/day 25.4

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2186 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 382 | 46% | -0.31% | 41% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-15T07:50 | SOXLBUSDT | surge | STOP | 1.0 | -3.25% | $-1.39 |
| 2026-12-15T07:50 | TQQQBUSDT | surge | STOP | 1.5 | -3.25% | $-1.39 |
| 2026-12-15T07:50 | MUBUSDT | surge | STOP | 1.5 | -3.25% | $-1.39 |
| 2026-12-15T07:50 | TAOUSDT | surge | STOP | 3.5 | -3.25% | $-1.43 |
| 2026-12-15T07:50 | HYPEUSDT | surge | STOP | 12.8 | -3.25% | $-1.42 |
| 2026-12-15T07:50 | CRCLBUSDT | bottom | STOP | 7.0 | -3.25% | $-1.41 |
| 2026-12-15T07:50 | EWYBUSDT | bottom | STOP | 14.8 | -3.25% | $-1.41 |
| 2026-12-15T07:50 | RWUSDUSDT | bottom | TIME | 24.0 | -0.24% | $-0.10 |
| 2026-12-14T15:45 | TSTUSDT | surge | STOP | 0.2 | -3.25% | $-1.39 |
| 2026-12-14T14:55 | SQQQBUSDT | surge | STOP | 4.0 | -3.25% | $-1.41 |
| 2026-12-14T14:55 | SOXSBUSDT | surge | STOP | 12.2 | -3.25% | $-1.38 |
| 2026-12-14T13:49 | TAOUSDT | surge | TARGET | 0.5 | +2.75% | $+1.20 |
| 2026-12-14T13:00 | WLFIUSDT | surge | STOP | 1.5 | -3.25% | $-1.42 |
| 2026-12-14T12:28 | ERAUSDT | surge | TARGET | 0.0 | +2.75% | $+1.20 |
| 2026-12-14T11:06 | WLFIUSDT | surge | TARGET | 0.5 | +2.75% | $+1.19 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-14T15:45 | TSLABUSDT | surge | 365.61 | 373.07 | +2.04% |
| 2026-12-15T12:55 | 币安人生USDT | surge | 0.4805 | 0.4824 | +0.40% |
| 2026-12-15T12:55 | CKBUSDT | surge | 0.001348 | 0.001341 | -0.52% |
| 2026-12-15T12:55 | JSTUSDT | surge | 0.1532 | 0.15264 | -0.37% |
| 2026-12-15T12:55 | OPGUSDT | surge | 0.152 | 0.1505 | -0.99% |
| 2026-12-15T12:55 | KAIAUSDT | surge | 0.0287 | 0.0287 | +0.00% |
| 2026-12-15T13:11 | ZROUSDT | surge | 0.642 | 0.641 | -0.16% |
| 2026-12-15T13:11 | MIRAUSDT | bottom | 0.03176 | 0.03157 | -0.60% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
