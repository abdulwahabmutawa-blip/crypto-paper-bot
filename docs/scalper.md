# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-12T20:14:25+00:00 · runs 7576 · equity **$490.75** (-50.92%) · cash $136.68 · open 7/10 · round trips 2523

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-506.95 · worst day $-50.94 · trades/day 25.7

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2153 | 49% | -0.28% | 46% | 46% | 7% |
| bottom | 370 | 46% | -0.30% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-12T08:23 | ARBUSDT | surge | STOP | 2.8 | -3.25% | $-1.51 |
| 2026-12-12T08:07 | BREVUSDT | bottom | TARGET | 5.2 | +2.75% | $+1.25 |
| 2026-12-12T07:18 | BLURUSDT | bottom | STOP | 4.5 | -3.25% | $-1.48 |
| 2026-12-12T07:02 | SPKUSDT | surge | TARGET | 2.5 | +2.75% | $+1.27 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-12T07:18 | FETUSDT | bottom | 0.0849 | 0.0856 | +0.82% |
| 2026-12-12T17:23 | ALGOUSDT | bottom | 0.0966 | 0.0954 | -1.24% |
| 2026-12-12T19:05 | ALLOUSDT | surge | 0.142 | 0.138 | -2.82% |
| 2026-12-12T20:12 | INITUSDT | surge | 0.15473 | 0.1525 | -1.44% |
| 2026-12-12T20:12 | SENTUSDT | surge | 0.02694 | 0.02681 | -0.48% |
| 2026-12-12T20:12 | BIOUSDT | bottom | 0.01237 | 0.01238 | +0.08% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
