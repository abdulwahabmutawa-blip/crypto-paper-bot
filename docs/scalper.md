# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-20T15:59:01+00:00 · runs 8041 · equity **$460.76** (-53.92%) · cash $41.79 · open 9/10 · round trips 2675

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-538.27 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2282 | 49% | -0.29% | 46% | 47% | 8% |
| bottom | 393 | 46% | -0.30% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-20T15:23 | MAGICUSDT | surge | STOP | 0.8 | -3.25% | $-1.39 |
| 2026-12-20T14:50 | ONDOUSDT | bottom | STOP | 0.2 | -3.25% | $-1.39 |
| 2026-12-20T14:16 | MARSCOINUSDT | surge | STOP | 0.5 | -3.25% | $-1.46 |
| 2026-12-20T14:16 | 牛来USDT | surge | STOP | 0.5 | -3.25% | $-1.46 |
| 2026-12-20T14:16 | ALGOUSDT | surge | STOP | 3.0 | -3.25% | $-1.41 |
| 2026-12-20T14:16 | BEAMXUSDT | surge | STOP | 4.2 | -3.25% | $-1.39 |
| 2026-12-20T14:16 | LDOUSDT | surge | STOP | 13.0 | -3.25% | $-1.46 |
| 2026-12-20T13:43 | LTCUSDT | bottom | TARGET | 9.0 | +2.75% | $+1.20 |
| 2026-12-20T13:43 | ARBUSDT | surge | TARGET | 8.8 | +2.75% | $+1.20 |
| 2026-12-20T11:13 | 0GUSDT | surge | STOP | 0.0 | -3.25% | $-1.44 |
| 2026-12-20T11:13 | CKBUSDT | surge | TARGET | 1.0 | +2.75% | $+1.18 |
| 2026-12-20T10:57 | ALGOUSDT | surge | TARGET | 2.2 | +2.75% | $+1.18 |
| 2026-12-20T09:54 | WLFIUSDT | bottom | TARGET | 5.0 | +2.75% | $+1.20 |
| 2026-12-20T09:39 | MORPHOUSDT | surge | TARGET | 16.0 | +2.75% | $+1.09 |
| 2026-12-20T08:20 | NOTUSDT | surge | STOP | 2.0 | -3.25% | $-1.44 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-19T22:44 | QNTUSDT | surge | 124.32 | 123.02 | -1.05% |
| 2026-12-20T00:23 | INJUSDT | surge | 5.151 | 5.006 | -2.81% |
| 2026-12-20T03:27 | TRXUSDT | bottom | 0.2816 | 0.2805 | -0.39% |
| 2026-12-20T11:13 | STRKUSDT | surge | 0.04988 | 0.05132 | +2.89% |
| 2026-12-20T14:16 | ETCUSDT | surge | 5.08 | 5.04 | -0.79% |
| 2026-12-20T14:16 | NVDABUSDT | bottom | 139.5 | 139.42 | -0.06% |
| 2026-12-20T15:57 | LTCUSDT | surge | 43.8 | 43.73 | -0.16% |
| 2026-12-20T15:57 | TAOUSDT | bottom | 170.7 | 170.5 | -0.12% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
