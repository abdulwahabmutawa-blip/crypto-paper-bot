# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-07T17:41:51+00:00 · runs 7399 · equity **$490.90** (-50.91%) · cash $0.00 · open 10/10 · round trips 2433

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-508.21 · worst day $-50.94 · trades/day 26.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2080 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 353 | 46% | -0.33% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-07T17:40 | CRCLBUSDT | surge | STOP | 1.5 | -3.25% | $-1.48 |
| 2026-12-07T17:22 | ONEUSDT | surge | TARGET | 0.0 | +2.75% | $+1.21 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-06T21:25 | ALLOUSDT | surge | 0.098 | 0.0974 | -0.61% |
| 2026-12-07T02:35 | BOMEUSDT | surge | 0.0004242 | 0.0004184 | -1.37% |
| 2026-12-07T12:11 | XLMUSDT | surge | 0.1231 | 0.1223 | -0.65% |
| 2026-12-07T14:47 | HBARUSDT | bottom | 0.04944 | 0.04998 | +1.09% |
| 2026-12-07T15:22 | SOXSBUSDT | surge | 52.71 | 53.26 | +1.04% |
| 2026-12-07T16:14 | HEIUSDT | surge | 0.0611 | 0.0604 | -1.15% |
| 2026-12-07T16:31 | LUNCUSDT | surge | 4.021e-05 | 3.974e-05 | -1.17% |
| 2026-12-07T17:22 | HYPEUSDT | bottom | 58.48 | 58.21 | -0.46% |
| 2026-12-07T17:40 | INITUSDT | surge | 0.11638 | 0.11807 | +1.45% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
