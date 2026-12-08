# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-08T02:27:03+00:00 · runs 7400 · equity **$490.72** (-50.93%) · cash $89.47 · open 8/10 · round trips 2437

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-508.59 · worst day $-50.94 · trades/day 25.9

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2084 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 353 | 46% | -0.33% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-08T02:25 | INITUSDT | surge | TARGET | 1.0 | +2.75% | $+1.21 |
| 2026-12-08T02:25 | LUNCUSDT | surge | STOP | 5.8 | -3.25% | $-1.43 |
| 2026-12-08T02:25 | SOXSBUSDT | surge | STOP | 10.8 | -3.25% | $-1.44 |
| 2026-12-08T02:25 | ALLOUSDT | surge | TARGET | 23.5 | +2.75% | $+1.28 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-07T02:35 | BOMEUSDT | surge | 0.0004242 | 0.0004163 | -1.86% |
| 2026-12-07T12:11 | XLMUSDT | surge | 0.1231 | 0.1231 | +0.00% |
| 2026-12-07T14:47 | HBARUSDT | bottom | 0.04944 | 0.04891 | -1.07% |
| 2026-12-07T16:14 | HEIUSDT | surge | 0.0611 | 0.0619 | +1.31% |
| 2026-12-07T17:22 | HYPEUSDT | bottom | 58.48 | 58.22 | -0.44% |
| 2026-12-08T02:25 | INITUSDT | surge | 0.11983 | 0.12008 | +0.21% |
| 2026-12-08T02:25 | MUBARAKUSDT | bottom | 0.02612 | 0.02619 | +0.27% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
