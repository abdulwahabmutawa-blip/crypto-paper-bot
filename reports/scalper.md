# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-09T14:11:44+00:00 · runs 7469 · equity **$489.47** (-51.05%) · cash $0.00 · open 10/10 · round trips 2474

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-510.67 · worst day $-50.94 · trades/day 26.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2116 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 358 | 45% | -0.35% | 40% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-09T13:34 | HYPEUSDT | surge | TARGET | 1.2 | +2.75% | $+1.23 |
| 2026-12-09T12:59 | SENTUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-09T12:59 | BNCBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-09T12:24 | MMTUSDT | surge | STOP | 18.8 | -3.25% | $-1.43 |
| 2026-12-09T11:48 | FFUSDT | surge | TARGET | 0.0 | +2.75% | $+1.24 |
| 2026-12-09T11:48 | OPGUSDT | surge | STOP | 5.2 | -3.25% | $-1.56 |
| 2026-12-09T11:48 | MONUSDT | bottom | STOP | 13.8 | -3.25% | $-1.46 |
| 2026-12-09T11:48 | RAREUSDT | surge | STOP | 17.0 | -3.25% | $-1.40 |
| 2026-12-09T11:48 | SKHYBUSDT | surge | TIME | 24.0 | -2.59% | $-1.22 |
| 2026-12-09T05:44 | EWYBUSDT | surge | TIME | 24.0 | -1.31% | $-0.60 |
| 2026-12-09T05:10 | KITEUSDT | surge | TIME | 24.0 | +0.77% | $+0.35 |
| 2026-12-09T01:13 | OPGUSDT | surge | TARGET | 0.5 | +2.75% | $+1.28 |
| 2026-12-09T00:21 | OPGUSDT | surge | TARGET | 7.5 | +2.75% | $+1.25 |
| 2026-12-08T18:35 | ANTBUSDT | surge | STOP | 0.5 | -3.25% | $-1.41 |
| 2026-12-08T17:59 | STRKUSDT | bottom | STOP | 1.0 | -3.25% | $-1.46 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-08T16:48 | TAOUSDT | bottom | 151.1 | 150.5 | -0.40% |
| 2026-12-08T18:35 | AMZNBUSDT | surge | 260.51 | 259.09 | -0.55% |
| 2026-12-09T05:10 | HBARUSDT | bottom | 0.04735 | 0.04827 | +1.94% |
| 2026-12-09T11:48 | DODOUSDT | surge | 0.03665 | 0.03667 | +0.05% |
| 2026-12-09T11:48 | PEPEUSDT | bottom | 3.64e-06 | 3.63e-06 | -0.27% |
| 2026-12-09T12:24 | WLFIUSDT | surge | 0.0075 | 0.0075 | +0.00% |
| 2026-12-09T12:59 | BNCBUSDT | surge | 2.71 | 2.69 | -0.74% |
| 2026-12-09T12:59 | BNBUSDT | surge | 455.79 | 456.63 | +0.18% |
| 2026-12-09T13:34 | BTTCUSDT | surge | 3.4e-07 | 3.4e-07 | +0.00% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
