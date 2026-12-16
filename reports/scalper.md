# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-16T03:42:03+00:00 · runs 7674 · equity **$458.62** (-54.14%) · cash $124.02 · open 7/10 · round trips 2575

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-541.12 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2192 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 383 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-15T07:50 | RWUSDUSDT | bottom | TIME | 24.0 | -0.24% | $-0.10 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-15T12:55 | 币安人生USDT | surge | 0.4805 | 0.4776 | -0.60% |
| 2026-12-16T03:40 | APEUSDT | surge | 0.0482 | 0.048 | -0.41% |
| 2026-12-16T03:40 | MEGAUSDT | surge | 0.03964 | 0.03959 | -0.13% |
| 2026-12-16T03:40 | TIAUSDT | surge | 0.2408 | 0.243 | +0.91% |
| 2026-12-16T03:40 | ARKUSDT | bottom | 0.1387 | 0.1362 | -1.80% |
| 2026-12-16T03:40 | ATUSDT | bottom | 0.0494 | 0.0501 | +1.42% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
