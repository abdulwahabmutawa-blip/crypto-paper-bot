# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-27T12:03:59+00:00 · runs 8639 · equity **$444.40** (-55.56%) · cash $0.00 · open 10/10 · round trips 2846

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-556.79 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2434 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 412 | 46% | -0.27% | 41% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-26T18:51 | ONDOUSDT | bottom | TIME | 24.0 | -1.65% | $-0.67 |
| 2026-12-26T16:44 | MONUSDT | surge | STOP | 1.0 | -3.25% | $-1.36 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-26T15:56 | SUIUSDT | bottom | 0.5698 | 0.5775 | +1.35% |
| 2026-12-27T00:47 | COWUSDT | bottom | 0.1105 | 0.1128 | +2.08% |
| 2026-12-27T02:23 | ZKCUSDT | bottom | 0.01832 | 0.01865 | +1.80% |
| 2026-12-27T04:31 | NIGHTUSDT | surge | 0.03936 | 0.03894 | -1.07% |
| 2026-12-27T07:19 | BEAMXUSDT | surge | 0.00345 | 0.003399 | -1.48% |
| 2026-12-27T08:05 | BARDUSDT | surge | 0.0863 | 0.0862 | -0.12% |
| 2026-12-27T08:36 | UNIUSDT | surge | 4.687 | 4.669 | -0.38% |
| 2026-12-27T09:29 | CRCLBUSDT | surge | 48.29 | 48.32 | +0.06% |
| 2026-12-27T12:03 | ALLOUSDT | surge | 0.1815 | 0.1831 | +0.88% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
