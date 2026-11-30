# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-11-30T23:46:03+00:00 · runs 7087 · equity **$504.43** (-49.56%) · cash $0.00 · open 10/10 · round trips 2326

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-498.82 · worst day $-50.94 · trades/day 26.7

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1992 | 48% | -0.28% | 46% | 47% | 7% |
| bottom | 334 | 45% | -0.37% | 40% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-11-30T23:44 | FETUSDT | bottom | TARGET | 7.0 | +2.75% | $+1.23 |
| 2026-11-30T23:44 | GOOGLBUSDT | surge | TARGET | 2.5 | +2.75% | $+1.27 |
| 2026-11-30T23:44 | ANTBUSDT | surge | TARGET | 2.2 | +2.75% | $+1.27 |
| 2026-11-30T15:59 | JSTUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-11-30T15:10 | SNXXBUSDT | surge | STOP | 0.0 | -3.25% | $-1.50 |
| 2026-11-30T15:10 | QQQBUSDT | surge | TIME | 24.0 | -0.40% | $-0.18 |
| 2026-11-30T14:54 | CRCLBUSDT | bottom | TARGET | 0.0 | +2.75% | $+1.25 |
| 2026-11-30T14:54 | MSTRBUSDT | bottom | TARGET | 0.0 | +2.75% | $+1.25 |
| 2026-11-30T14:54 | ANTBUSDT | surge | TARGET | 4.0 | +2.75% | $+1.22 |
| 2026-11-30T14:54 | MUBUSDT | surge | TARGET | 13.0 | +2.75% | $+1.22 |
| 2026-11-30T14:38 | 2ZUSDT | surge | STOP | 0.0 | -3.25% | $-1.46 |
| 2026-11-30T14:38 | SKYUSDT | surge | TARGET | 3.2 | +2.75% | $+1.27 |
| 2026-11-30T14:22 | NBISBUSDT | surge | STOP | 23.5 | -3.25% | $-1.51 |
| 2026-11-30T11:11 | SKYUSDT | surge | TARGET | 0.2 | +2.75% | $+1.22 |
| 2026-11-30T11:11 | SKHYBUSDT | surge | TARGET | 7.5 | +2.75% | $+1.25 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-30T06:31 | TSLABUSDT | surge | 409.47 | 412.45 | +0.73% |
| 2026-11-30T10:39 | 币安人生USDT | surge | 0.457 | 0.465 | +1.75% |
| 2026-11-30T11:11 | SKHYBUSDT | surge | 128.6 | 129.41 | +0.63% |
| 2026-11-30T11:11 | MUBARAKUSDT | surge | 0.0233 | 0.02369 | +1.67% |
| 2026-11-30T14:54 | SPCXBUSDT | surge | 135.64 | 137.28 | +1.21% |
| 2026-11-30T15:59 | MUBUSDT | surge | 687.04 | 695.41 | +1.22% |
| 2026-11-30T23:44 | MSTRBUSDT | surge | 83.63 | 83.58 | -0.06% |
| 2026-11-30T23:44 | DEXEUSDT | surge | 1.195 | 1.196 | +0.08% |
| 2026-11-30T23:44 | EWYBUSDT | surge | 146.36 | 146.22 | -0.10% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
