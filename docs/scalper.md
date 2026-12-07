# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-07T01:28:25+00:00 · runs 7353 · equity **$494.69** (-50.53%) · cash $88.95 · open 8/10 · round trips 2402

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-504.72 · worst day $-50.94 · trades/day 25.8

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2058 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 344 | 45% | -0.37% | 40% | 43% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-07T01:26 | KORUBUSDT | bottom | STOP | 0.2 | -3.25% | $-1.45 |
| 2026-12-07T01:26 | NVDABUSDT | surge | STOP | 10.2 | -3.25% | $-1.52 |
| 2026-12-07T01:26 | BMNRBUSDT | surge | STOP | 11.8 | -3.25% | $-1.50 |
| 2026-12-07T01:26 | MUBUSDT | surge | STOP | 11.8 | -3.25% | $-1.50 |
| 2026-12-07T00:52 | SKHYBUSDT | surge | STOP | 11.2 | -3.25% | $-1.50 |
| 2026-12-07T00:17 | ESPUSDT | surge | TARGET | 1.2 | +2.75% | $+1.24 |
| 2026-12-06T22:51 | PHAUSDT | surge | STOP | 1.2 | -3.25% | $-1.52 |
| 2026-12-06T21:25 | ESPUSDT | surge | TARGET | 3.5 | +2.75% | $+1.23 |
| 2026-12-06T21:25 | AAVEUSDT | surge | TARGET | 7.2 | +2.75% | $+1.27 |
| 2026-12-06T17:44 | EIGENUSDT | surge | STOP | 4.0 | -3.25% | $-1.50 |
| 2026-12-06T14:46 | NVDABUSDT | surge | TARGET | 0.0 | +2.75% | $+1.23 |
| 2026-12-06T14:46 | KORUBUSDT | surge | TARGET | 1.2 | +2.75% | $+1.27 |
| 2026-12-06T14:28 | MUBARAKUSDT | surge | STOP | 0.5 | -3.25% | $-1.50 |
| 2026-12-06T13:35 | BTTCUSDT | surge | STOP | 0.0 | -3.25% | $-1.50 |
| 2026-12-06T13:35 | MAGICUSDT | surge | TARGET | 10.0 | +2.75% | $+1.28 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-06T01:50 | RWUSDUSDT | bottom | 1 | 1 | +0.00% |
| 2026-12-06T13:17 | RENDERUSDT | surge | 1.07 | 1.058 | -1.12% |
| 2026-12-06T14:46 | QQQBUSDT | surge | 659.76 | 650.94 | -1.34% |
| 2026-12-06T21:25 | ALLOUSDT | surge | 0.098 | 0.097 | -1.02% |
| 2026-12-07T00:17 | WUSDT | surge | 0.00801 | 0.008 | -0.12% |
| 2026-12-07T01:26 | SPCXBUSDT | bottom | 131.14 | 131.33 | +0.14% |
| 2026-12-07T01:26 | ANTBUSDT | bottom | 123.69 | 126.54 | +2.30% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
