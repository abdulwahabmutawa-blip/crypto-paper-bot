# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-07T17:07:28+00:00 · runs 7397 · equity **$490.41** (-50.96%) · cash $0.00 · open 10/10 · round trips 2431

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-507.94 · worst day $-50.94 · trades/day 26.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2078 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 353 | 46% | -0.33% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-07T17:05 | SOMIUSDT | surge | STOP | 1.0 | -3.25% | $-1.48 |
| 2026-12-07T16:31 | SOPHUSDT | surge | STOP | 0.5 | -3.25% | $-1.48 |
| 2026-12-07T16:14 | LINEAUSDT | surge | TARGET | 0.2 | +2.75% | $+1.25 |
| 2026-12-07T15:56 | COINBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.25 |
| 2026-12-07T15:56 | QNTUSDT | bottom | TARGET | 0.8 | +2.75% | $+1.19 |
| 2026-12-07T15:56 | INJUSDT | bottom | TARGET | 2.2 | +2.75% | $+1.20 |
| 2026-12-07T15:56 | INITUSDT | surge | TARGET | 3.5 | +2.75% | $+1.24 |
| 2026-12-07T15:22 | CRCLBUSDT | surge | TARGET | 0.2 | +2.75% | $+1.19 |
| 2026-12-07T15:04 | QQQBUSDT | surge | TIME | 24.0 | -2.42% | $-1.13 |
| 2026-12-07T14:47 | SOXSBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.16 |
| 2026-12-07T14:47 | NVDABUSDT | bottom | STOP | 1.8 | -3.25% | $-1.42 |
| 2026-12-07T14:47 | CHIPUSDT | surge | STOP | 2.5 | -3.25% | $-1.47 |
| 2026-12-07T14:13 | HYPEUSDT | bottom | STOP | 1.0 | -3.25% | $-1.42 |
| 2026-12-07T13:21 | SOMIUSDT | surge | STOP | 1.0 | -3.25% | $-1.47 |
| 2026-12-07T12:47 | METUSDT | surge | STOP | 0.5 | -3.25% | $-1.47 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-06T21:25 | ALLOUSDT | surge | 0.098 | 0.0983 | +0.31% |
| 2026-12-07T02:35 | BOMEUSDT | surge | 0.0004242 | 0.0004175 | -1.58% |
| 2026-12-07T12:11 | XLMUSDT | surge | 0.1231 | 0.122 | -0.89% |
| 2026-12-07T14:47 | HBARUSDT | bottom | 0.04944 | 0.04968 | +0.49% |
| 2026-12-07T15:22 | SOXSBUSDT | surge | 52.71 | 52.61 | -0.19% |
| 2026-12-07T15:56 | CRCLBUSDT | surge | 47.09 | 46.09 | -2.12% |
| 2026-12-07T16:14 | HEIUSDT | surge | 0.0611 | 0.0605 | -0.98% |
| 2026-12-07T16:31 | LUNCUSDT | surge | 4.021e-05 | 3.987e-05 | -0.85% |
| 2026-12-07T17:05 | ONEUSDT | surge | 0.000911 | 0.000932 | +2.31% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
