# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-24T04:55:31+00:00 · runs 8345 · equity **$462.59** (-53.74%) · cash $0.00 · open 10/10 · round trips 2770

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-535.83 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2366 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 404 | 46% | -0.30% | 41% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-23T11:40 | ASTERUSDT | surge | TIME | 24.0 | +0.53% | $+0.22 |
| 2026-12-23T11:23 | BANKUSDT | bottom | STOP | 2.5 | -3.25% | $-1.32 |
| 2026-12-23T10:28 | WLFIUSDT | surge | TARGET | 2.2 | +2.75% | $+1.14 |
| 2026-12-23T08:31 | MIRAUSDT | bottom | TARGET | 0.2 | +2.75% | $+1.10 |
| 2026-12-23T08:14 | KAITOUSDT | surge | STOP | 0.2 | -3.25% | $-1.35 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-23T06:51 | RWUSDUSDT | bottom | 0.9996 | 0.9997 | +0.01% |
| 2026-12-23T07:57 | LAYERUSDT | bottom | 0.0342 | 0.0338 | -1.17% |
| 2026-12-23T11:40 | PEPEUSDT | bottom | 3.86e-06 | 3.91e-06 | +1.30% |
| 2026-12-23T12:49 | ASTERUSDT | surge | 0.4062 | 0.4004 | -1.43% |
| 2026-12-23T13:58 | PROMUSDT | surge | 3.829 | 3.902 | +1.91% |
| 2026-12-23T15:06 | SPCXBUSDT | surge | 157.53 | 155.77 | -1.12% |
| 2026-12-23T20:16 | NBISBUSDT | surge | 94.99 | 94.88 | -0.12% |
| 2026-12-23T21:35 | DRAMBUSDT | surge | 40.99 | 40.48 | -1.24% |
| 2026-12-24T01:47 | PLUMEUSDT | surge | 0.00833 | 0.00819 | -1.68% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
