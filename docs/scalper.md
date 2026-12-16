# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-16T06:51:06+00:00 · runs 7685 · equity **$456.95** (-54.31%) · cash $0.00 · open 10/10 · round trips 2580

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-540.40 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2194 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 386 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-16T06:49 | ATUSDT | bottom | TARGET | 3.0 | +2.75% | $+1.14 |
| 2026-12-16T06:14 | TIAUSDT | surge | STOP | 2.5 | -3.25% | $-1.34 |
| 2026-12-16T04:49 | MEMEUSDT | bottom | TARGET | 0.2 | +2.75% | $+1.13 |
| 2026-12-16T04:49 | APEUSDT | surge | TARGET | 1.0 | +2.75% | $+1.14 |
| 2026-12-16T03:58 | ARKUSDT | bottom | STOP | 0.0 | -3.25% | $-1.34 |
| 2026-12-16T03:40 | MIRAUSDT | bottom | STOP | 0.2 | -3.25% | $-1.36 |
| 2026-12-16T03:40 | ZROUSDT | surge | STOP | 1.8 | -3.25% | $-1.36 |
| 2026-12-16T03:40 | KAIAUSDT | surge | STOP | 3.2 | -3.25% | $-1.36 |
| 2026-12-16T03:40 | OPGUSDT | surge | STOP | 0.5 | -3.25% | $-1.36 |
| 2026-12-16T03:40 | JSTUSDT | surge | TARGET | 5.2 | +2.75% | $+1.15 |
| 2026-12-16T03:40 | CKBUSDT | surge | STOP | 0.8 | -3.25% | $-1.36 |
| 2026-12-16T03:40 | TSLABUSDT | surge | TARGET | 22.8 | +2.75% | $+1.14 |
| 2026-12-15T07:50 | SOXLBUSDT | surge | STOP | 1.0 | -3.25% | $-1.39 |
| 2026-12-15T07:50 | TQQQBUSDT | surge | STOP | 1.5 | -3.25% | $-1.39 |
| 2026-12-15T07:50 | MUBUSDT | surge | STOP | 1.5 | -3.25% | $-1.39 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-15T12:55 | 币安人生USDT | surge | 0.4805 | 0.4863 | +1.21% |
| 2026-12-16T03:40 | MEGAUSDT | surge | 0.03964 | 0.03879 | -2.14% |
| 2026-12-16T03:58 | XLMUSDT | bottom | 0.1169 | 0.1161 | -0.68% |
| 2026-12-16T04:15 | SPCXBUSDT | surge | 149.86 | 150.21 | +0.23% |
| 2026-12-16T04:15 | DRAMBUSDT | surge | 39.6 | 39.63 | +0.08% |
| 2026-12-16T04:49 | APEUSDT | surge | 0.0494 | 0.0484 | -2.02% |
| 2026-12-16T04:49 | CFGUSDT | bottom | 0.053 | 0.0527 | -0.57% |
| 2026-12-16T06:14 | REUSDT | surge | 0.1668 | 0.164 | -1.68% |
| 2026-12-16T06:49 | SENTUSDT | surge | 0.02336 | 0.02317 | -0.81% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
