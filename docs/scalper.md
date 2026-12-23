# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-23T02:43:58+00:00 · runs 8250 · equity **$458.92** (-54.11%) · cash $0.00 · open 10/10 · round trips 2743

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-537.24 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2343 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 400 | 46% | -0.31% | 41% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-23T02:42 | WLFIUSDT | surge | STOP | 1.2 | -3.25% | $-1.36 |
| 2026-12-23T02:26 | XLMUSDT | surge | STOP | 3.5 | -3.25% | $-1.41 |
| 2026-12-23T01:54 | CHZUSDT | surge | STOP | 0.2 | -3.25% | $-1.39 |
| 2026-12-23T01:22 | AAVEUSDT | surge | STOP | 2.5 | -3.25% | $-1.41 |
| 2026-12-23T01:22 | CHZUSDT | surge | TARGET | 3.8 | +2.75% | $+1.17 |
| 2026-12-23T01:07 | PEPEUSDT | surge | STOP | 2.2 | -3.25% | $-1.41 |
| 2026-12-23T01:07 | TRXUSDT | bottom | TIME | 24.0 | +2.06% | $+0.84 |
| 2026-12-22T23:46 | MONUSDT | surge | STOP | 1.0 | -3.25% | $-1.41 |
| 2026-12-22T22:34 | AEROUSDT | surge | TARGET | 0.2 | +2.75% | $+1.14 |
| 2026-12-22T22:34 | APTUSDT | surge | TARGET | 1.0 | +2.75% | $+1.17 |
| 2026-12-22T22:34 | FLUXUSDT | surge | TARGET | 1.2 | +2.75% | $+1.15 |
| 2026-12-22T22:34 | PEPEUSDT | surge | TARGET | 1.5 | +2.75% | $+1.18 |
| 2026-12-22T22:01 | WUSDT | surge | TARGET | 3.2 | +2.75% | $+1.11 |
| 2026-12-22T21:44 | WLFIUSDT | surge | TARGET | 0.0 | +2.75% | $+1.17 |
| 2026-12-22T21:27 | WLFIUSDT | surge | TARGET | 0.0 | +2.75% | $+1.15 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 766.19 | -0.72% |
| 2026-12-22T11:23 | ASTERUSDT | surge | 0.3967 | 0.3945 | -0.55% |
| 2026-12-22T21:44 | SHIBUSDT | surge | 3.23e-06 | 3.17e-06 | -1.86% |
| 2026-12-22T23:46 | BNCBUSDT | surge | 2.97 | 2.91 | -2.02% |
| 2026-12-23T01:07 | ZKUSDT | surge | 0.00625 | 0.00616 | -1.44% |
| 2026-12-23T01:22 | CKBUSDT | surge | 0.001305 | 0.001293 | -0.92% |
| 2026-12-23T01:54 | STRKUSDT | surge | 0.055 | 0.05402 | -1.78% |
| 2026-12-23T02:26 | EGLDUSDT | surge | 2.436 | 2.436 | +0.00% |
| 2026-12-23T02:42 | PUMPUSDT | bottom | 0.002469 | 0.002474 | +0.20% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
