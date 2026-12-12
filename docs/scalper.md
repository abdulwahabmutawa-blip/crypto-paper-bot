# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-12T08:25:14+00:00 · runs 7565 · equity **$494.75** (-50.52%) · cash $44.98 · open 9/10 · round trips 2512

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-502.48 · worst day $-50.94 · trades/day 25.6

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2144 | 49% | -0.27% | 46% | 46% | 7% |
| bottom | 368 | 46% | -0.30% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-12T08:23 | ARBUSDT | surge | STOP | 2.8 | -3.25% | $-1.51 |
| 2026-12-12T08:07 | BREVUSDT | bottom | TARGET | 5.2 | +2.75% | $+1.25 |
| 2026-12-12T07:18 | BLURUSDT | bottom | STOP | 4.5 | -3.25% | $-1.48 |
| 2026-12-12T07:02 | SPKUSDT | surge | TARGET | 2.5 | +2.75% | $+1.27 |
| 2026-12-12T05:57 | MARSCOINUSDT | surge | STOP | 1.0 | -3.25% | $-1.50 |
| 2026-12-12T05:08 | AVAXUSDT | surge | TARGET | 2.2 | +2.75% | $+1.25 |
| 2026-12-12T04:03 | XPLUSDT | surge | TARGET | 1.2 | +2.75% | $+1.25 |
| 2026-12-12T03:14 | JSTUSDT | surge | TARGET | 17.2 | +2.75% | $+1.23 |
| 2026-12-12T02:57 | PORTALUSDT | bottom | TARGET | 0.0 | +2.75% | $+1.25 |
| 2026-12-12T02:40 | CKBUSDT | bottom | TARGET | 7.8 | +2.75% | $+1.23 |
| 2026-12-12T02:40 | ONGUSDT | surge | STOP | 7.8 | -3.25% | $-1.45 |
| 2026-12-11T14:19 | SAPIENUSDT | bottom | TARGET | 4.2 | +2.75% | $+1.23 |
| 2026-12-11T11:19 | NMRUSDT | surge | TARGET | 1.0 | +2.75% | $+1.25 |
| 2026-12-11T10:30 | STRKUSDT | bottom | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-11T10:30 | DIAUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-11T09:57 | LUNCUSDT | surge | 3.902e-05 | 3.889e-05 | -0.33% |
| 2026-12-12T03:14 | AAVEUSDT | bottom | 87.39 | 87.02 | -0.42% |
| 2026-12-12T04:52 | ENAUSDT | surge | 0.1019 | 0.1001 | -1.77% |
| 2026-12-12T05:08 | AVAXUSDT | surge | 5.972 | 5.858 | -1.91% |
| 2026-12-12T07:02 | SPKUSDT | surge | 0.012895 | 0.012929 | +0.26% |
| 2026-12-12T07:02 | SKYUSDT | surge | 0.042 | 0.0413 | -1.67% |
| 2026-12-12T07:18 | FETUSDT | bottom | 0.0849 | 0.0849 | +0.00% |
| 2026-12-12T08:07 | STRKUSDT | bottom | 0.03957 | 0.03951 | -0.15% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
