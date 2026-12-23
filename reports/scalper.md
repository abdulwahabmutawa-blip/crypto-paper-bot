# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-23T01:40:06+00:00 · runs 8246 · equity **$463.28** (-53.67%) · cash $0.00 · open 10/10 · round trips 2740

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-533.08 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2340 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 400 | 46% | -0.31% | 41% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-22T21:27 | BNCBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.19 |
| 2026-12-22T21:27 | SOXSBUSDT | surge | STOP | 6.2 | -3.25% | $-1.35 |
| 2026-12-22T21:10 | FLUXUSDT | surge | TARGET | 4.0 | +2.75% | $+1.08 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 774.09 | +0.30% |
| 2026-12-22T11:23 | ASTERUSDT | surge | 0.3967 | 0.3962 | -0.13% |
| 2026-12-22T21:44 | SHIBUSDT | surge | 3.23e-06 | 3.2e-06 | -0.93% |
| 2026-12-22T22:34 | XLMUSDT | surge | 0.1166 | 0.1136 | -2.57% |
| 2026-12-22T23:46 | BNCBUSDT | surge | 2.97 | 2.92 | -1.68% |
| 2026-12-23T01:07 | WLFIUSDT | surge | 0.0065 | 0.0064 | -1.54% |
| 2026-12-23T01:07 | ZKUSDT | surge | 0.00625 | 0.00622 | -0.48% |
| 2026-12-23T01:22 | CHZUSDT | surge | 0.00668 | 0.00655 | -1.95% |
| 2026-12-23T01:22 | CKBUSDT | surge | 0.001305 | 0.001311 | +0.46% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
