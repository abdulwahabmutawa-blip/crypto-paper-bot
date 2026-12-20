# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-20T08:06:20+00:00 · runs 8011 · equity **$467.35** (-53.27%) · cash $-0.00 · open 10/10 · round trips 2660

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-532.50 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2270 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 390 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-20T05:38 | XPLUSDT | surge | STOP | 6.2 | -3.25% | $-1.49 |
| 2026-12-20T04:32 | EGLDUSDT | surge | TARGET | 1.8 | +2.75% | $+1.21 |
| 2026-12-20T04:32 | BARDUSDT | surge | STOP | 1.8 | -3.25% | $-1.43 |
| 2026-12-20T04:32 | SHELLUSDT | surge | STOP | 6.2 | -3.25% | $-1.45 |
| 2026-12-20T03:27 | PENDLEUSDT | surge | STOP | 5.8 | -3.25% | $-1.32 |
| 2026-12-20T02:38 | VETUSDT | surge | STOP | 0.5 | -3.25% | $-1.50 |
| 2026-12-20T02:38 | PYTHUSDT | surge | STOP | 4.2 | -3.25% | $-1.45 |
| 2026-12-20T01:49 | VETUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-20T01:00 | BARDUSDT | surge | TARGET | 0.0 | +2.75% | $+1.24 |
| 2026-12-20T01:00 | SPCXBUSDT | surge | TIME | 24.0 | +0.83% | $+0.36 |
| 2026-12-20T00:43 | VETUSDT | surge | TARGET | 7.5 | +2.75% | $+1.20 |
| 2026-12-20T00:23 | ANTBUSDT | surge | TIME | 24.0 | +0.50% | $+0.21 |
| 2026-12-19T23:00 | EIGENUSDT | surge | TARGET | 0.8 | +2.75% | $+1.23 |
| 2026-12-19T22:44 | CRWVBUSDT | surge | TIME | 24.0 | +0.41% | $+0.17 |
| 2026-12-19T22:11 | ENAUSDT | surge | TARGET | 0.5 | +2.75% | $+1.12 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-19T17:19 | MORPHOUSDT | surge | 1.732 | 1.748 | +0.92% |
| 2026-12-19T22:44 | QNTUSDT | surge | 124.32 | 123.71 | -0.49% |
| 2026-12-20T00:23 | INJUSDT | surge | 5.151 | 5.077 | -1.44% |
| 2026-12-20T01:00 | LDOUSDT | surge | 0.2265 | 0.2268 | +0.13% |
| 2026-12-20T03:27 | TRXUSDT | bottom | 0.2816 | 0.2826 | +0.36% |
| 2026-12-20T04:32 | ARBUSDT | surge | 0.113 | 0.1135 | +0.44% |
| 2026-12-20T04:32 | WLFIUSDT | bottom | 0.0067 | 0.0067 | +0.00% |
| 2026-12-20T04:32 | LTCUSDT | bottom | 42.37 | 42.69 | +0.76% |
| 2026-12-20T06:10 | NOTUSDT | surge | 0.000297 | 0.000294 | -1.01% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
