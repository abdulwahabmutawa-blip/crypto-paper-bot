# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2027-01-01T20:53:23+00:00 · runs 9048 · equity **$433.62** (-56.64%) · cash $0.00 · open 10/10 · round trips 2982

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-563.90 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2549 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 433 | 47% | -0.27% | 40% | 40% | 20% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2027-01-01T20:51 | 1000CHEEMSUSDT | surge | TARGET | 1.0 | +2.75% | $+1.09 |
| 2027-01-01T20:35 | TSLABUSDT | surge | TIME | 24.0 | +0.79% | $+0.30 |
| 2027-01-01T20:01 | SPCXBUSDT | surge | TIME | 24.0 | +1.23% | $+0.47 |
| 2027-01-01T19:44 | 1000CHEEMSUSDT | surge | TARGET | 1.5 | +2.75% | $+1.06 |
| 2027-01-01T19:27 | QNTUSDT | surge | TARGET | 1.2 | +2.75% | $+1.06 |
| 2027-01-01T18:20 | PENGUUSDT | surge | STOP | 0.2 | -3.25% | $-1.26 |
| 2027-01-01T17:46 | DASHUSDT | bottom | TARGET | 17.0 | +2.75% | $+1.06 |
| 2027-01-01T17:46 | ANTBUSDT | bottom | TIME | 24.0 | -1.25% | $-0.47 |
| 2027-01-01T13:51 | HYPEUSDT | surge | TARGET | 17.2 | +2.75% | $+1.05 |
| 2027-01-01T10:46 | AEROUSDT | bottom | TARGET | 11.2 | +2.75% | $+1.06 |
| 2027-01-01T07:14 | WINUSDT | surge | STOP | 7.8 | -3.25% | $-1.25 |
| 2027-01-01T02:49 | BANKUSDT | surge | TARGET | 3.5 | +2.75% | $+1.06 |
| 2026-12-31T23:19 | NVDABUSDT | bottom | TIME | 24.0 | -1.18% | $-0.46 |
| 2026-12-31T23:19 | SNDKBUSDT | bottom | TIME | 24.0 | -2.46% | $-0.97 |
| 2026-12-31T23:01 | WINUSDT | surge | TARGET | 11.8 | +2.75% | $+1.07 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2027-01-01T17:46 | FOGOUSDT | surge | 0.0013 | 0.0013 | +0.00% |
| 2027-01-01T17:46 | 牛来USDT | surge | 0.03593 | 0.03511 | -2.28% |
| 2027-01-01T17:46 | HYPEUSDT | surge | 73.35 | 72.5 | -1.16% |
| 2027-01-01T17:46 | ENAUSDT | surge | 0.1307 | 0.1289 | -1.38% |
| 2027-01-01T18:20 | ZECUSDT | surge | 1041.8 | 1024.8 | -1.63% |
| 2027-01-01T19:27 | TAOUSDT | bottom | 152.9 | 152.7 | -0.13% |
| 2027-01-01T20:01 | ZAMAUSDT | bottom | 0.03714 | 0.03736 | +0.59% |
| 2027-01-01T20:35 | TRUMPUSDT | bottom | 0.726 | 0.729 | +0.41% |
| 2027-01-01T20:51 | FETUSDT | surge | 0.0736 | 0.073 | -0.82% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
