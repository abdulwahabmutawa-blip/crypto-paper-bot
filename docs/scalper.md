# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-07T12:13:36+00:00 · runs 7380 · equity **$493.68** (-50.63%) · cash $0.00 · open 10/10 · round trips 2415

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-503.62 · worst day $-50.94 · trades/day 26.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2066 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 349 | 46% | -0.33% | 40% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-07T12:11 | PROMUSDT | surge | STOP | 1.2 | -3.25% | $-1.53 |
| 2026-12-07T12:11 | SOXSBUSDT | surge | STOP | 3.0 | -3.25% | $-1.45 |
| 2026-12-07T12:11 | ONEUSDT | surge | STOP | 8.5 | -3.25% | $-1.49 |
| 2026-12-07T12:11 | SPCXBUSDT | bottom | TARGET | 10.5 | +2.75% | $+1.22 |
| 2026-12-07T12:11 | WUSDT | surge | STOP | 11.5 | -3.25% | $-1.51 |
| 2026-12-07T12:11 | RENDERUSDT | surge | TARGET | 19.5 | +2.75% | $+1.27 |
| 2026-12-07T07:15 | ZKUSDT | bottom | TARGET | 4.8 | +2.75% | $+1.26 |
| 2026-12-07T05:49 | 牛来USDT | surge | STOP | 0.2 | -3.25% | $-1.50 |
| 2026-12-07T05:15 | MSTRBUSDT | surge | TARGET | 2.8 | +2.75% | $+1.24 |
| 2026-12-07T02:18 | MAGICUSDT | surge | TARGET | 0.0 | +2.75% | $+1.24 |
| 2026-12-07T02:18 | WLFIUSDT | bottom | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-07T02:01 | RWUSDUSDT | bottom | TIME | 24.0 | -0.24% | $-0.11 |
| 2026-12-07T01:43 | ANTBUSDT | bottom | TARGET | 0.0 | +2.75% | $+1.22 |
| 2026-12-07T01:26 | KORUBUSDT | bottom | STOP | 0.2 | -3.25% | $-1.45 |
| 2026-12-07T01:26 | NVDABUSDT | surge | STOP | 10.2 | -3.25% | $-1.52 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-06T14:46 | QQQBUSDT | surge | 659.76 | 650.25 | -1.44% |
| 2026-12-06T21:25 | ALLOUSDT | surge | 0.098 | 0.0985 | +0.51% |
| 2026-12-07T02:35 | BOMEUSDT | surge | 0.0004242 | 0.0004283 | +0.97% |
| 2026-12-07T12:11 | SPCXBUSDT | surge | 136.25 | 134.05 | -1.61% |
| 2026-12-07T12:11 | SOMIUSDT | surge | 0.1405 | 0.1401 | -0.28% |
| 2026-12-07T12:11 | INITUSDT | surge | 0.1129 | 0.11246 | -0.39% |
| 2026-12-07T12:11 | CHIPUSDT | surge | 0.02034 | 0.02023 | -0.54% |
| 2026-12-07T12:11 | XLMUSDT | surge | 0.1231 | 0.1217 | -1.14% |
| 2026-12-07T12:11 | METUSDT | surge | 0.1684 | 0.165 | -2.02% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
