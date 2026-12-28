# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-28T02:25:13+00:00 · runs 8690 · equity **$435.42** (-56.46%) · cash $0.00 · open 10/10 · round trips 2861

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-560.47 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2445 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 416 | 47% | -0.26% | 41% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-28T01:51 | SOXSBUSDT | surge | TARGET | 0.2 | +2.75% | $+1.05 |
| 2026-12-28T01:51 | HOMEUSDT | surge | TARGET | 2.8 | +2.75% | $+1.04 |
| 2026-12-28T01:19 | MONUSDT | bottom | TARGET | 1.2 | +2.75% | $+1.04 |
| 2026-12-28T00:15 | ALLOUSDT | surge | STOP | 12.0 | -3.25% | $-1.25 |
| 2026-12-27T23:59 | SOXLBUSDT | surge | STOP | 2.0 | -3.25% | $-1.26 |
| 2026-12-27T23:59 | ZKCUSDT | bottom | STOP | 21.2 | -3.25% | $-1.29 |
| 2026-12-27T23:43 | PUMPUSDT | surge | STOP | 2.5 | -3.25% | $-1.25 |
| 2026-12-27T22:55 | 牛来USDT | surge | STOP | 6.0 | -3.25% | $-1.27 |
| 2026-12-27T21:48 | BARDUSDT | surge | STOP | 13.5 | -3.25% | $-1.30 |
| 2026-12-27T20:47 | INITUSDT | surge | STOP | 1.8 | -3.25% | $-1.29 |
| 2026-12-27T19:14 | NIGHTUSDT | surge | TARGET | 14.5 | +2.75% | $+1.10 |
| 2026-12-27T18:59 | ZILUSDT | surge | TARGET | 4.8 | +2.75% | $+1.07 |
| 2026-12-27T16:40 | SUIUSDT | bottom | TIME | 24.0 | +0.45% | $+0.18 |
| 2026-12-27T13:50 | UNIUSDT | surge | STOP | 5.0 | -3.25% | $-1.30 |
| 2026-12-27T12:33 | COWUSDT | bottom | TARGET | 11.5 | +2.75% | $+1.07 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-27T07:19 | BEAMXUSDT | surge | 0.00345 | 0.003417 | -0.96% |
| 2026-12-27T09:29 | CRCLBUSDT | surge | 48.29 | 46.83 | -3.02% |
| 2026-12-27T12:33 | LTCUSDT | surge | 42.65 | 41.71 | -2.20% |
| 2026-12-27T19:14 | BCHUSDT | surge | 189.2 | 184.8 | -2.33% |
| 2026-12-27T23:43 | ALGOUSDT | bottom | 0.1015 | 0.1032 | +1.67% |
| 2026-12-27T23:59 | STRKUSDT | bottom | 0.05856 | 0.05793 | -1.08% |
| 2026-12-28T01:19 | MIRAUSDT | bottom | 0.0252 | 0.0248 | -1.59% |
| 2026-12-28T02:07 | SOXSBUSDT | surge | 39.1 | 38.91 | -0.49% |
| 2026-12-28T02:23 | ZILUSDT | surge | 0.001109 | 0.001107 | -0.18% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
