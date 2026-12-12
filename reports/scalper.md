# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-12T23:02:49+00:00 · runs 7586 · equity **$485.83** (-51.42%) · cash $132.78 · open 7/10 · round trips 2527

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-512.79 · worst day $-50.94 · trades/day 25.8

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2156 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 371 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-12T21:37 | VANAUSDT | surge | STOP | 0.0 | -3.25% | $-1.45 |
| 2026-12-12T21:03 | ALGOUSDT | bottom | STOP | 3.5 | -3.25% | $-1.45 |
| 2026-12-12T20:46 | INITUSDT | surge | STOP | 0.5 | -3.25% | $-1.48 |
| 2026-12-12T20:29 | ALLOUSDT | surge | STOP | 1.0 | -3.25% | $-1.45 |
| 2026-12-12T20:12 | QNTUSDT | surge | TARGET | 0.2 | +2.75% | $+1.23 |
| 2026-12-12T20:12 | AAVEUSDT | bottom | TARGET | 16.8 | +2.75% | $+1.26 |
| 2026-12-12T19:56 | WINUSDT | surge | TARGET | 2.0 | +2.75% | $+1.24 |
| 2026-12-12T19:05 | GIGGLEUSDT | surge | STOP | 0.2 | -3.25% | $-1.46 |
| 2026-12-12T17:40 | GIGGLEUSDT | surge | TARGET | 0.0 | +2.75% | $+1.23 |
| 2026-12-12T17:23 | STRKUSDT | bottom | STOP | 2.2 | -3.25% | $-1.52 |
| 2026-12-12T17:23 | SKYUSDT | surge | STOP | 3.5 | -3.25% | $-1.50 |
| 2026-12-12T17:23 | SPKUSDT | surge | STOP | 2.2 | -3.25% | $-1.50 |
| 2026-12-12T17:23 | AVAXUSDT | surge | STOP | 8.8 | -3.25% | $-1.51 |
| 2026-12-12T17:23 | ENAUSDT | surge | STOP | 4.8 | -3.25% | $-1.50 |
| 2026-12-12T17:23 | LUNCUSDT | surge | TIME | 24.0 | -0.99% | $-0.44 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-12T07:18 | FETUSDT | bottom | 0.0849 | 0.085 | +0.12% |
| 2026-12-12T20:12 | SENTUSDT | surge | 0.02694 | 0.02634 | -2.23% |
| 2026-12-12T20:12 | BIOUSDT | bottom | 0.01237 | 0.01228 | -0.73% |
| 2026-12-12T21:03 | BABYUSDT | bottom | 0.00522 | 0.00533 | +2.11% |
| 2026-12-12T21:53 | ZROUSDT | surge | 0.668 | 0.656 | -1.80% |
| 2026-12-12T23:01 | SKYUSDT | surge | 0.04189 | 0.04167 | -0.53% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
