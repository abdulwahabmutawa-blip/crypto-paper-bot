# Fleet Status — 2026-12-12 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | JPM | No trade; daily mark fell for 12-11 | $830.93 (vs $831.53) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 9/10 seats | 12 round trips closed (10 TARGET, 1 STOP, 1 TIME), net +$10.83 | $498.37 (vs $488.67) |
| Watcher (sentinel, no capital) | — | Grok risk scan still not refreshed (~52d stale) | n/a |

## Changed
- **scalper**: 12 round-trip exits this window — 10 TARGET, 1 STOP (ONGUSDT, −$1.45), 1 TIME (RWUSDUSDT, −$0.10); net pnl +$10.83. Seats refilled from 2/10 up to 9/10 open (last opened: AVAXUSDT 05:08 UTC). Equity $488.67 → $498.37 (+$9.70).
- **meanrev**: no trade, still holding JPM (2.7432 units); daily mark for 12-11 posted, value $831.53 → $830.93 (−$0.60).
- **crypto**, **sentiment**: no trades, no position changes, values unchanged.
- **Cycle cadence**: ran 09:11→14:39 UTC and 02:43→05:11 UTC (12-11/12-12), gap ~11h — at the high end of but within the documented queue-throttling range (bot.yml notes a measured max gap of 675 min ≈ 11.25h), not a new issue.

## Needs a look
- **scalper equity** ($498.37) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~52 days (~1261h) stale.
- `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~93 days stale, unchanged.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives, not part of this repo's current fleet.
