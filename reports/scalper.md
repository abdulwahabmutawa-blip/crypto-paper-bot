# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-16T14:57:12+00:00 · runs 7695 · equity **$453.98** (-54.60%) · cash $245.45 · open 4/10 · round trips 2588

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.31%/trade · realized $-545.37 · worst day $-50.94 · trades/day 25.4

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2201 | 48% | -0.31% | 46% | 47% | 8% |
| bottom | 387 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-16T14:55 | PROMUSDT | surge | TARGET | 1.8 | +2.75% | $+1.13 |
| 2026-12-16T14:55 | TRUMPUSDT | surge | TARGET | 3.0 | +2.75% | $+1.10 |
| 2026-12-16T14:55 | SENTUSDT | surge | STOP | 3.0 | -3.25% | $-1.38 |
| 2026-12-16T14:55 | REUSDT | surge | STOP | 3.2 | -3.25% | $-1.30 |
| 2026-12-16T14:55 | CFGUSDT | bottom | STOP | 5.8 | -3.25% | $-1.37 |
| 2026-12-16T14:55 | 币安人生USDT | surge | TIME | 24.0 | -1.00% | $-0.42 |
| 2026-12-16T08:49 | APEUSDT | surge | STOP | 3.8 | -3.25% | $-1.37 |
| 2026-12-16T07:06 | MEGAUSDT | surge | STOP | 3.2 | -3.25% | $-1.34 |
| 2026-12-16T06:49 | ATUSDT | bottom | TARGET | 3.0 | +2.75% | $+1.14 |
| 2026-12-16T06:14 | TIAUSDT | surge | STOP | 2.5 | -3.25% | $-1.34 |
| 2026-12-16T04:49 | MEMEUSDT | bottom | TARGET | 0.2 | +2.75% | $+1.13 |
| 2026-12-16T04:49 | APEUSDT | surge | TARGET | 1.0 | +2.75% | $+1.14 |
| 2026-12-16T03:58 | ARKUSDT | bottom | STOP | 0.0 | -3.25% | $-1.34 |
| 2026-12-16T03:40 | MIRAUSDT | bottom | STOP | 0.2 | -3.25% | $-1.36 |
| 2026-12-16T03:40 | ZROUSDT | surge | STOP | 1.8 | -3.25% | $-1.36 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-16T03:58 | XLMUSDT | bottom | 0.1169 | 0.1137 | -2.74% |
| 2026-12-16T04:15 | SPCXBUSDT | surge | 149.86 | 149.37 | -0.33% |
| 2026-12-16T04:15 | DRAMBUSDT | surge | 39.6 | 40.19 | +1.49% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
