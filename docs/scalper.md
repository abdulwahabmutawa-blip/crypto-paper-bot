# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-07T15:41:18+00:00 · runs 7392 · equity **$496.46** (-50.35%) · cash $0.00 · open 10/10 · round trips 2424

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-511.12 · worst day $-50.94 · trades/day 26.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2073 | 49% | -0.29% | 46% | 47% | 7% |
| bottom | 351 | 45% | -0.35% | 40% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-07T15:22 | CRCLBUSDT | surge | TARGET | 0.2 | +2.75% | $+1.19 |
| 2026-12-07T15:04 | QQQBUSDT | surge | TIME | 24.0 | -2.42% | $-1.13 |
| 2026-12-07T14:47 | SOXSBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.16 |
| 2026-12-07T14:47 | NVDABUSDT | bottom | STOP | 1.8 | -3.25% | $-1.42 |
| 2026-12-07T14:47 | CHIPUSDT | surge | STOP | 2.5 | -3.25% | $-1.47 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-06T21:25 | ALLOUSDT | surge | 0.098 | 0.0995 | +1.53% |
| 2026-12-07T02:35 | BOMEUSDT | surge | 0.0004242 | 0.0004313 | +1.67% |
| 2026-12-07T12:11 | INITUSDT | surge | 0.1129 | 0.11569 | +2.47% |
| 2026-12-07T12:11 | XLMUSDT | surge | 0.1231 | 0.1253 | +1.79% |
| 2026-12-07T13:21 | INJUSDT | bottom | 5.168 | 5.334 | +3.21% |
| 2026-12-07T14:47 | HBARUSDT | bottom | 0.04944 | 0.05018 | +1.50% |
| 2026-12-07T14:47 | QNTUSDT | bottom | 116.37 | 119.72 | +2.88% |
| 2026-12-07T15:04 | COINBUSDT | surge | 94.07 | 97.5 | +3.65% |
| 2026-12-07T15:22 | SOXSBUSDT | surge | 52.71 | 51.78 | -1.76% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
