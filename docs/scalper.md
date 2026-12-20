# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-20T04:01:42+00:00 · runs 7995 · equity **$468.87** (-53.11%) · cash $-0.00 · open 10/10 · round trips 2656

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-529.33 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2266 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 390 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-19T22:11 | EIGENUSDT | surge | TARGET | 5.5 | +2.75% | $+1.27 |
| 2026-12-19T22:11 | QNTBUSDT | surge | TIME | 24.0 | -0.24% | $-0.11 |
| 2026-12-19T21:21 | ENAUSDT | surge | TARGET | 2.0 | +2.75% | $+1.18 |
| 2026-12-19T21:21 | MAGICUSDT | surge | STOP | 6.5 | -3.25% | $-1.26 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-19T17:19 | MORPHOUSDT | surge | 1.732 | 1.728 | -0.23% |
| 2026-12-19T22:11 | SHELLUSDT | surge | 0.03227 | 0.03163 | -1.98% |
| 2026-12-19T22:44 | QNTUSDT | surge | 124.32 | 123.82 | -0.40% |
| 2026-12-19T23:00 | XPLUSDT | surge | 0.02636 | 0.02608 | -1.06% |
| 2026-12-20T00:23 | INJUSDT | surge | 5.151 | 5.088 | -1.22% |
| 2026-12-20T01:00 | LDOUSDT | surge | 0.2265 | 0.2263 | -0.09% |
| 2026-12-20T02:38 | BARDUSDT | surge | 0.0936 | 0.0954 | +1.92% |
| 2026-12-20T02:38 | EGLDUSDT | surge | 2.642 | 2.614 | -1.06% |
| 2026-12-20T03:27 | TRXUSDT | bottom | 0.2816 | 0.2816 | +0.00% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
