# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-13T08:08:17+00:00 · runs 7591 · equity **$481.02** (-51.90%) · cash $0.00 · open 10/10 · round trips 2532

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-515.79 · worst day $-50.94 · trades/day 25.6

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2159 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 373 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-13T07:33 | FETUSDT | bottom | TIME | 24.0 | +0.34% | $+0.15 |
| 2026-12-13T06:59 | SKYUSDT | surge | TARGET | 6.5 | +2.75% | $+1.22 |
| 2026-12-13T06:59 | ZROUSDT | surge | STOP | 1.5 | -3.25% | $-1.44 |
| 2026-12-13T06:59 | BABYUSDT | bottom | STOP | 5.0 | -3.25% | $-1.45 |
| 2026-12-13T06:59 | SENTUSDT | surge | STOP | 3.2 | -3.25% | $-1.48 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-12T20:12 | BIOUSDT | bottom | 0.01237 | 0.01227 | -0.81% |
| 2026-12-13T06:59 | UNIUSDT | surge | 4.023 | 4.002 | -0.52% |
| 2026-12-13T06:59 | ETHFIUSDT | surge | 0.3715 | 0.3671 | -1.18% |
| 2026-12-13T06:59 | HYPEUSDT | surge | 61.9 | 61.87 | -0.05% |
| 2026-12-13T06:59 | SOXLBUSDT | surge | 35.26 | 35.37 | +0.31% |
| 2026-12-13T06:59 | KORUBUSDT | surge | 6.89 | 6.93 | +0.58% |
| 2026-12-13T06:59 | MUBARAKUSDT | surge | 0.02808 | 0.02767 | -1.46% |
| 2026-12-13T06:59 | TRUMPUSDT | surge | 0.76 | 0.752 | -1.05% |
| 2026-12-13T07:33 | EULUSDT | surge | 0.764 | 0.741 | -3.01% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
