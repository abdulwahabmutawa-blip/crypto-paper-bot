# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-07T14:32:08+00:00 · runs 7388 · equity **$484.53** (-51.55%) · cash $0.00 · open 10/10 · round trips 2419

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-509.45 · worst day $-50.94 · trades/day 26.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2069 | 49% | -0.29% | 46% | 47% | 7% |
| bottom | 350 | 45% | -0.34% | 40% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-07T14:13 | HYPEUSDT | bottom | STOP | 1.0 | -3.25% | $-1.42 |
| 2026-12-07T13:21 | SOMIUSDT | surge | STOP | 1.0 | -3.25% | $-1.47 |
| 2026-12-07T12:47 | METUSDT | surge | STOP | 0.5 | -3.25% | $-1.47 |
| 2026-12-07T12:47 | SPCXBUSDT | surge | STOP | 0.5 | -3.25% | $-1.47 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-06T14:46 | QQQBUSDT | surge | 659.76 | 645.8 | -2.12% |
| 2026-12-06T21:25 | ALLOUSDT | surge | 0.098 | 0.0958 | -2.24% |
| 2026-12-07T02:35 | BOMEUSDT | surge | 0.0004242 | 0.0004153 | -2.10% |
| 2026-12-07T12:11 | INITUSDT | surge | 0.1129 | 0.11064 | -2.00% |
| 2026-12-07T12:11 | CHIPUSDT | surge | 0.02034 | 0.01987 | -2.31% |
| 2026-12-07T12:11 | XLMUSDT | surge | 0.1231 | 0.1209 | -1.79% |
| 2026-12-07T12:47 | NVDABUSDT | bottom | 131.02 | 129.12 | -1.45% |
| 2026-12-07T13:21 | INJUSDT | bottom | 5.168 | 5.145 | -0.45% |
| 2026-12-07T14:13 | SOXSBUSDT | surge | 52.06 | 52.75 | +1.33% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
