# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-24T11:05:43+00:00 · runs 8370 · equity **$467.89** (-53.21%) · cash $0.00 · open 10/10 · round trips 2775

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.27%/trade · realized $-531.89 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2369 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 406 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-24T10:27 | 牛来USDT | surge | TARGET | 3.0 | +2.75% | $+1.14 |
| 2026-12-24T09:24 | PROMUSDT | surge | TARGET | 19.2 | +2.75% | $+1.08 |
| 2026-12-24T08:37 | PLUMEUSDT | surge | TARGET | 6.5 | +2.75% | $+1.20 |
| 2026-12-24T08:06 | LAYERUSDT | bottom | TIME | 24.0 | +1.50% | $+0.63 |
| 2026-12-24T07:04 | RWUSDUSDT | bottom | TIME | 24.0 | -0.24% | $-0.10 |
| 2026-12-24T01:47 | MINIMAXBUSDT | surge | TARGET | 10.0 | +2.75% | $+1.16 |
| 2026-12-23T21:35 | ZILUSDT | surge | TARGET | 3.2 | +2.75% | $+1.17 |
| 2026-12-23T20:16 | 币安人生USDT | surge | STOP | 5.2 | -3.25% | $-1.40 |
| 2026-12-23T18:09 | CUSDT | surge | TARGET | 2.5 | +2.75% | $+1.14 |
| 2026-12-23T15:41 | SHIBUSDT | surge | STOP | 17.8 | -3.25% | $-1.42 |
| 2026-12-23T15:24 | FORMUSDT | surge | TARGET | 6.5 | +2.75% | $+1.11 |
| 2026-12-23T15:06 | MINIMAXBUSDT | surge | TARGET | 4.5 | +2.75% | $+1.17 |
| 2026-12-23T14:49 | BNCBUSDT | surge | TARGET | 14.8 | +2.75% | $+1.15 |
| 2026-12-23T13:58 | MUBARAKUSDT | surge | STOP | 5.2 | -3.25% | $-1.32 |
| 2026-12-23T12:49 | JTOUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-23T11:40 | PEPEUSDT | bottom | 3.86e-06 | 3.94e-06 | +2.07% |
| 2026-12-23T12:49 | ASTERUSDT | surge | 0.4062 | 0.4063 | +0.02% |
| 2026-12-23T15:06 | SPCXBUSDT | surge | 157.53 | 156.94 | -0.37% |
| 2026-12-23T20:16 | NBISBUSDT | surge | 94.99 | 95.84 | +0.89% |
| 2026-12-23T21:35 | DRAMBUSDT | surge | 40.99 | 40.58 | -1.00% |
| 2026-12-24T08:06 | ARBUSDT | surge | 0.1115 | 0.1113 | -0.18% |
| 2026-12-24T08:37 | BEAMXUSDT | surge | 0.003544 | 0.003486 | -1.64% |
| 2026-12-24T09:24 | SENTUSDT | surge | 0.02812 | 0.02862 | +1.78% |
| 2026-12-24T10:27 | 牛来USDT | surge | 0.03735 | 0.03666 | -1.85% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
