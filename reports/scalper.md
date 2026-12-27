# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-27T01:04:22+00:00 · runs 8598 · equity **$441.20** (-55.88%) · cash $116.50 · open 7/10 · round trips 2840

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-558.21 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2429 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 411 | 46% | -0.28% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-27T00:47 | AIGENSYNUSDT | bottom | TARGET | 8.8 | +2.75% | $+1.07 |
| 2026-12-27T00:15 | BEAMXUSDT | surge | STOP | 6.5 | -3.25% | $-1.29 |
| 2026-12-26T22:22 | TAOUSDT | surge | STOP | 2.5 | -3.25% | $-1.29 |
| 2026-12-26T21:34 | GRAMUSDT | surge | STOP | 2.0 | -3.25% | $-1.29 |
| 2026-12-26T21:34 | CRVUSDT | surge | STOP | 8.0 | -3.25% | $-1.31 |
| 2026-12-26T19:23 | API3USDT | surge | STOP | 0.0 | -3.25% | $-1.31 |
| 2026-12-26T18:51 | TAOUSDT | surge | TARGET | 5.5 | +2.75% | $+1.10 |
| 2026-12-26T18:51 | ONDOUSDT | bottom | TIME | 24.0 | -1.65% | $-0.67 |
| 2026-12-26T16:44 | MONUSDT | surge | STOP | 1.0 | -3.25% | $-1.36 |
| 2026-12-26T15:56 | INITUSDT | surge | STOP | 1.0 | -3.25% | $-1.26 |
| 2026-12-26T15:56 | MAGICUSDT | surge | STOP | 4.2 | -3.25% | $-1.31 |
| 2026-12-26T15:56 | NVDABUSDT | bottom | TIME | 24.0 | +0.99% | $+0.40 |
| 2026-12-26T15:17 | GUNUSDT | surge | TARGET | 0.0 | +2.75% | $+1.12 |
| 2026-12-26T15:00 | SOXLBUSDT | bottom | TIME | 24.0 | -0.14% | $-0.06 |
| 2026-12-26T14:27 | IOUSDT | surge | STOP | 0.2 | -3.25% | $-1.31 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-26T03:28 | KAVAUSDT | surge | 0.028 | 0.02779 | -0.75% |
| 2026-12-26T11:22 | CAKEUSDT | surge | 1.535 | 1.514 | -1.37% |
| 2026-12-26T15:56 | SUIUSDT | bottom | 0.5698 | 0.5635 | -1.11% |
| 2026-12-26T18:51 | GUNUSDT | bottom | 0.001062 | 0.00108 | +1.69% |
| 2026-12-27T00:47 | COWUSDT | bottom | 0.1105 | 0.1102 | -0.27% |
| 2026-12-27T01:03 | API3USDT | surge | 0.1557 | 0.1562 | +0.32% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
