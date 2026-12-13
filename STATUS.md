# Fleet Status — 2026-12-13 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | JPM | No trade; no new daily mark (weekend, markets closed) | $830.93 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 7/10 seats | 20 round trips closed (6 TARGET, 13 STOP, 1 TIME), net −$12.28 | $485.83 (vs $498.37) |
| Watcher (sentinel, no capital) | — | Grok risk scan still not refreshed (~53d stale) | n/a |

## Changed
- **scalper**: 20 round-trip exits this window — 6 TARGET, 13 STOP, 1 TIME; net pnl −$12.28. Seats went 9/10 → 7/10 (6 new opens, more closes than opens). Equity $498.37 → $485.83 (−$12.54).
- **crypto**, **sentiment**: no trades, no position changes, values unchanged.
- **meanrev**: no trade; still holding JPM (2.7432 units). No new daily mark posted — last mark is 12-11 (Friday close), expected over the weekend.
- **Cycle cadence**: last commit 2026-12-12 23:04 UTC, ~6.1h before this digest ran — within the documented queue-throttling range (bot.yml: measured max gap 675 min ≈ 11.25h), not a new issue.

## Needs a look
- **scalper equity** ($485.83) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~53 days (~1285h) stale.
- `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~94 days stale, unchanged.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives, not part of this repo's current fleet.
