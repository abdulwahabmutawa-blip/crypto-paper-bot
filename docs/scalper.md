# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-16T03:59:48+00:00 · runs 7675 · equity **$457.88** (-54.21%) · cash $123.01 · open 7/10 · round trips 2576

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.31%/trade · realized $-542.46 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2192 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 384 | 46% | -0.32% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-15T07:50 | TAOUSDT | surge | STOP | 3.5 | -3.25% | $-1.43 |
| 2026-12-15T07:50 | HYPEUSDT | surge | STOP | 12.8 | -3.25% | $-1.42 |
| 2026-12-15T07:50 | CRCLBUSDT | bottom | STOP | 7.0 | -3.25% | $-1.41 |
| 2026-12-15T07:50 | EWYBUSDT | bottom | STOP | 14.8 | -3.25% | $-1.41 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-15T12:55 | 币安人生USDT | surge | 0.4805 | 0.4779 | -0.54% |
| 2026-12-16T03:40 | APEUSDT | surge | 0.0482 | 0.0488 | +1.24% |
| 2026-12-16T03:40 | MEGAUSDT | surge | 0.03964 | 0.03949 | -0.38% |
| 2026-12-16T03:40 | TIAUSDT | surge | 0.2408 | 0.2403 | -0.21% |
| 2026-12-16T03:40 | ATUSDT | bottom | 0.0494 | 0.0498 | +0.81% |
| 2026-12-16T03:58 | XLMUSDT | bottom | 0.1169 | 0.1168 | -0.09% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
