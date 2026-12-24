# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-24T15:36:38+00:00 · runs 8386 · equity **$469.64** (-53.04%) · cash $-0.00 · open 10/10 · round trips 2781

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.27%/trade · realized $-530.85 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2374 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 407 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-24T15:18 | PLUMEUSDT | surge | TARGET | 2.8 | +2.75% | $+1.14 |
| 2026-12-24T15:18 | SPCXBUSDT | surge | TIME | 24.0 | -0.98% | $-0.43 |
| 2026-12-24T13:02 | ASTERUSDT | surge | TIME | 24.0 | -0.37% | $-0.15 |
| 2026-12-24T12:28 | SENTUSDT | surge | TARGET | 3.0 | +2.75% | $+1.11 |
| 2026-12-24T11:54 | 牛来USDT | surge | STOP | 1.2 | -3.25% | $-1.39 |
| 2026-12-24T11:54 | PEPEUSDT | bottom | TIME | 24.0 | +1.82% | $+0.77 |
| 2026-12-24T10:27 | 牛来USDT | surge | TARGET | 3.0 | +2.75% | $+1.14 |
| 2026-12-24T09:24 | PROMUSDT | surge | TARGET | 19.2 | +2.75% | $+1.08 |
| 2026-12-24T08:37 | PLUMEUSDT | surge | TARGET | 6.5 | +2.75% | $+1.20 |
| 2026-12-24T08:06 | LAYERUSDT | bottom | TIME | 24.0 | +1.50% | $+0.63 |
| 2026-12-24T07:04 | RWUSDUSDT | bottom | TIME | 24.0 | -0.24% | $-0.10 |
| 2026-12-24T01:47 | MINIMAXBUSDT | surge | TARGET | 10.0 | +2.75% | $+1.16 |
| 2026-12-23T21:35 | ZILUSDT | surge | TARGET | 3.2 | +2.75% | $+1.17 |
| 2026-12-23T20:16 | 币安人生USDT | surge | STOP | 5.2 | -3.25% | $-1.40 |
| 2026-12-23T18:09 | CUSDT | surge | TARGET | 2.5 | +2.75% | $+1.14 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-23T20:16 | NBISBUSDT | surge | 94.99 | 97.21 | +2.34% |
| 2026-12-23T21:35 | DRAMBUSDT | surge | 40.99 | 40.94 | -0.12% |
| 2026-12-24T08:06 | ARBUSDT | surge | 0.1115 | 0.1112 | -0.27% |
| 2026-12-24T08:37 | BEAMXUSDT | surge | 0.003544 | 0.003501 | -1.21% |
| 2026-12-24T11:54 | INJUSDT | surge | 5.325 | 5.323 | -0.04% |
| 2026-12-24T11:54 | COINBUSDT | surge | 100.99 | 101.73 | +0.73% |
| 2026-12-24T13:02 | PROMUSDT | surge | 3.952 | 4.038 | +2.18% |
| 2026-12-24T15:18 | CRVUSDT | surge | 0.1404 | 0.1393 | -0.78% |
| 2026-12-24T15:18 | WLFIUSDT | surge | 0.007 | 0.0069 | -1.43% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
