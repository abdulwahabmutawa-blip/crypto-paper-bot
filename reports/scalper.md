# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-26T17:32:58+00:00 · runs 8569 · equity **$445.65** (-55.43%) · cash $39.74 · open 9/10 · round trips 2832

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-553.22 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2423 | 49% | -0.29% | 46% | 46% | 8% |
| bottom | 409 | 46% | -0.28% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-26T16:44 | MONUSDT | surge | STOP | 1.0 | -3.25% | $-1.36 |
| 2026-12-26T15:56 | INITUSDT | surge | STOP | 1.0 | -3.25% | $-1.26 |
| 2026-12-26T15:56 | MAGICUSDT | surge | STOP | 4.2 | -3.25% | $-1.31 |
| 2026-12-26T15:56 | NVDABUSDT | bottom | TIME | 24.0 | +0.99% | $+0.40 |
| 2026-12-26T15:17 | GUNUSDT | surge | TARGET | 0.0 | +2.75% | $+1.12 |
| 2026-12-26T15:00 | SOXLBUSDT | bottom | TIME | 24.0 | -0.14% | $-0.06 |
| 2026-12-26T14:27 | IOUSDT | surge | STOP | 0.2 | -3.25% | $-1.31 |
| 2026-12-26T11:22 | VANAUSDT | surge | TARGET | 0.0 | +2.75% | $+1.08 |
| 2026-12-26T11:22 | MAGICUSDT | surge | TARGET | 13.5 | +2.75% | $+1.15 |
| 2026-12-26T09:58 | ORCAUSDT | surge | STOP | 0.2 | -3.25% | $-1.30 |
| 2026-12-26T09:58 | NOTUSDT | surge | STOP | 0.5 | -3.25% | $-1.30 |
| 2026-12-26T08:50 | TOWNSUSDT | surge | STOP | 0.2 | -3.25% | $-1.31 |
| 2026-12-26T07:48 | TIAUSDT | surge | STOP | 8.2 | -3.25% | $-1.34 |
| 2026-12-26T07:16 | ZKCUSDT | surge | TARGET | 0.0 | +2.75% | $+1.10 |
| 2026-12-26T05:57 | FOGOUSDT | surge | STOP | 0.0 | -3.25% | $-1.31 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-25T18:32 | ONDOUSDT | bottom | 0.1573 | 0.1542 | -1.97% |
| 2026-12-26T03:28 | KAVAUSDT | surge | 0.028 | 0.02783 | -0.61% |
| 2026-12-26T11:22 | CAKEUSDT | surge | 1.535 | 1.521 | -0.91% |
| 2026-12-26T13:03 | TAOUSDT | surge | 176.6 | 177.4 | +0.45% |
| 2026-12-26T13:20 | CRVUSDT | surge | 0.1416 | 0.1407 | -0.64% |
| 2026-12-26T15:56 | AIGENSYNUSDT | bottom | 0.01192 | 0.01208 | +1.34% |
| 2026-12-26T15:56 | SUIUSDT | bottom | 0.5698 | 0.5706 | +0.14% |
| 2026-12-26T17:31 | BEAMXUSDT | surge | 0.003453 | 0.003435 | -0.52% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
