# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-06T14:48:15+00:00 · runs 7324 · equity **$502.35** (-49.77%) · cash $0.00 · open 10/10 · round trips 2392

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-497.96 · worst day $-50.94 · trades/day 26.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2049 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 343 | 45% | -0.36% | 40% | 43% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-06T14:46 | NVDABUSDT | surge | TARGET | 0.0 | +2.75% | $+1.23 |
| 2026-12-06T14:46 | KORUBUSDT | surge | TARGET | 1.2 | +2.75% | $+1.27 |
| 2026-12-06T14:28 | MUBARAKUSDT | surge | STOP | 0.5 | -3.25% | $-1.50 |
| 2026-12-06T13:35 | BTTCUSDT | surge | STOP | 0.0 | -3.25% | $-1.50 |
| 2026-12-06T13:35 | MAGICUSDT | surge | TARGET | 10.0 | +2.75% | $+1.28 |
| 2026-12-06T13:17 | PHAUSDT | surge | TARGET | 1.5 | +2.75% | $+1.22 |
| 2026-12-06T13:17 | POLYXUSDT | surge | TARGET | 0.0 | +2.75% | $+1.22 |
| 2026-12-06T13:17 | ENSUSDT | surge | TARGET | 2.8 | +2.75% | $+1.25 |
| 2026-12-06T13:17 | ESPUSDT | surge | TARGET | 1.0 | +2.75% | $+1.23 |
| 2026-12-06T13:17 | LDOUSDT | surge | TARGET | 1.5 | +2.75% | $+1.23 |
| 2026-12-06T13:17 | RAYUSDT | surge | TARGET | 2.8 | +2.75% | $+1.25 |
| 2026-12-06T13:17 | TRXUSDT | bottom | TARGET | 14.0 | +2.75% | $+1.24 |
| 2026-12-06T10:11 | PROMUSDT | surge | STOP | 0.5 | -3.25% | $-1.46 |
| 2026-12-06T09:35 | APTUSDT | surge | TARGET | 6.8 | +2.75% | $+1.24 |
| 2026-12-06T09:00 | SAHARAUSDT | surge | STOP | 2.0 | -3.25% | $-1.41 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-06T01:50 | RWUSDUSDT | bottom | 1 | 1.0001 | +0.01% |
| 2026-12-06T13:17 | SKHYBUSDT | surge | 133.65 | 135.95 | +1.72% |
| 2026-12-06T13:17 | EIGENUSDT | surge | 0.0713 | 0.0705 | -1.12% |
| 2026-12-06T13:17 | MUBUSDT | surge | 736.72 | 747.98 | +1.53% |
| 2026-12-06T13:17 | BMNRBUSDT | surge | 12.12 | 12.13 | +0.08% |
| 2026-12-06T13:17 | RENDERUSDT | surge | 1.07 | 1.057 | -1.21% |
| 2026-12-06T13:35 | AAVEUSDT | surge | 83.13 | 83.16 | +0.04% |
| 2026-12-06T14:46 | NVDABUSDT | surge | 142 | 141.49 | -0.36% |
| 2026-12-06T14:46 | QQQBUSDT | surge | 659.76 | 659.75 | -0.00% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
