# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-23T07:59:23+00:00 · runs 8270 · equity **$459.92** (-54.01%) · cash $0.00 · open 10/10 · round trips 2753

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-538.39 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2352 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 401 | 46% | -0.30% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-23T07:57 | KAITOUSDT | surge | TARGET | 0.0 | +2.75% | $+1.16 |
| 2026-12-23T07:57 | ALLOUSDT | surge | TARGET | 0.5 | +2.75% | $+1.13 |
| 2026-12-23T07:57 | CHZUSDT | surge | STOP | 3.0 | -3.25% | $-1.33 |
| 2026-12-23T07:41 | KAITOUSDT | surge | TARGET | 0.2 | +2.75% | $+1.13 |
| 2026-12-23T07:07 | CKBUSDT | surge | STOP | 5.5 | -3.25% | $-1.39 |
| 2026-12-23T07:07 | ZKUSDT | surge | STOP | 5.8 | -3.25% | $-1.36 |
| 2026-12-23T06:51 | EGLDUSDT | surge | STOP | 3.5 | -3.25% | $-1.40 |
| 2026-12-23T04:34 | PUMPUSDT | bottom | TARGET | 1.8 | +2.75% | $+1.11 |
| 2026-12-23T04:34 | STRKUSDT | surge | STOP | 2.5 | -3.25% | $-1.35 |
| 2026-12-23T03:14 | EGLDUSDT | surge | TARGET | 0.5 | +2.75% | $+1.15 |
| 2026-12-23T02:42 | WLFIUSDT | surge | STOP | 1.2 | -3.25% | $-1.36 |
| 2026-12-23T02:26 | XLMUSDT | surge | STOP | 3.5 | -3.25% | $-1.41 |
| 2026-12-23T01:54 | CHZUSDT | surge | STOP | 0.2 | -3.25% | $-1.39 |
| 2026-12-23T01:22 | AAVEUSDT | surge | STOP | 2.5 | -3.25% | $-1.41 |
| 2026-12-23T01:22 | CHZUSDT | surge | TARGET | 3.8 | +2.75% | $+1.17 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 779.9 | +1.05% |
| 2026-12-22T11:23 | ASTERUSDT | surge | 0.3967 | 0.3993 | +0.66% |
| 2026-12-22T21:44 | SHIBUSDT | surge | 3.23e-06 | 3.21e-06 | -0.62% |
| 2026-12-22T23:46 | BNCBUSDT | surge | 2.97 | 2.93 | -1.35% |
| 2026-12-23T04:34 | PROMUSDT | surge | 3.787 | 3.701 | -2.27% |
| 2026-12-23T06:51 | RWUSDUSDT | bottom | 0.9996 | 0.9997 | +0.01% |
| 2026-12-23T07:57 | KAITOUSDT | surge | 0.1147 | 0.1133 | -1.22% |
| 2026-12-23T07:57 | WLFIUSDT | surge | 0.0065 | 0.0065 | +0.00% |
| 2026-12-23T07:57 | LAYERUSDT | bottom | 0.0342 | 0.0341 | -0.29% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
