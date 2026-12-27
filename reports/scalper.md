# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-27T14:21:26+00:00 · runs 8648 · equity **$442.76** (-55.72%) · cash $-0.00 · open 10/10 · round trips 2848

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-557.03 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2435 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 413 | 46% | -0.26% | 41% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-27T13:50 | UNIUSDT | surge | STOP | 5.0 | -3.25% | $-1.30 |
| 2026-12-27T12:33 | COWUSDT | bottom | TARGET | 11.5 | +2.75% | $+1.07 |
| 2026-12-27T12:03 | PROMUSDT | surge | STOP | 0.0 | -3.25% | $-1.29 |
| 2026-12-27T11:32 | CAKEUSDT | surge | TIME | 24.0 | -1.16% | $-0.47 |
| 2026-12-27T09:29 | PIXELUSDT | surge | TARGET | 1.2 | +2.75% | $+1.10 |
| 2026-12-27T03:30 | KAVAUSDT | surge | TIME | 24.0 | -0.25% | $-0.10 |
| 2026-12-27T02:23 | GUNUSDT | bottom | TARGET | 7.2 | +2.75% | $+1.11 |
| 2026-12-27T01:51 | API3USDT | surge | TARGET | 0.5 | +2.75% | $+1.07 |
| 2026-12-27T00:47 | AIGENSYNUSDT | bottom | TARGET | 8.8 | +2.75% | $+1.07 |
| 2026-12-27T00:15 | BEAMXUSDT | surge | STOP | 6.5 | -3.25% | $-1.29 |
| 2026-12-26T22:22 | TAOUSDT | surge | STOP | 2.5 | -3.25% | $-1.29 |
| 2026-12-26T21:34 | GRAMUSDT | surge | STOP | 2.0 | -3.25% | $-1.29 |
| 2026-12-26T21:34 | CRVUSDT | surge | STOP | 8.0 | -3.25% | $-1.31 |
| 2026-12-26T19:23 | API3USDT | surge | STOP | 0.0 | -3.25% | $-1.31 |
| 2026-12-26T18:51 | TAOUSDT | surge | TARGET | 5.5 | +2.75% | $+1.10 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-26T15:56 | SUIUSDT | bottom | 0.5698 | 0.5743 | +0.79% |
| 2026-12-27T02:23 | ZKCUSDT | bottom | 0.01832 | 0.01841 | +0.49% |
| 2026-12-27T04:31 | NIGHTUSDT | surge | 0.03936 | 0.03897 | -0.99% |
| 2026-12-27T07:19 | BEAMXUSDT | surge | 0.00345 | 0.003473 | +0.67% |
| 2026-12-27T08:05 | BARDUSDT | surge | 0.0863 | 0.0855 | -0.93% |
| 2026-12-27T09:29 | CRCLBUSDT | surge | 48.29 | 48.16 | -0.27% |
| 2026-12-27T12:03 | ALLOUSDT | surge | 0.1815 | 0.1798 | -0.94% |
| 2026-12-27T12:33 | LTCUSDT | surge | 42.65 | 42.76 | +0.26% |
| 2026-12-27T13:50 | ZILUSDT | surge | 0.001034 | 0.001038 | +0.39% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
