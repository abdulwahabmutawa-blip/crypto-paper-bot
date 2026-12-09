# Fleet Status — 2026-12-09 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade (still in CASH since 11-12) | $1,027.21 |
| meanrev | JPM | No trade; new daily mark landed for 12-08 | $854.58 (vs $863.52) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 18 round trips; seats refilled 8/10 → 10/10 | $487.93 (vs $493.57) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~50d stale) | n/a |

## Changed
- **scalper**: 18 round trips closed over the last 24h (mix of TARGET/STOP/TIME exits); seats back to full 10/10 (were 8/10 yesterday). Equity $493.57 → $487.93 (-$5.64). TVKUSDT seat still stuck open underneath.
- **meanrev**: no trade, still holding JPM (2.7432 units); new daily mark posted for 12-08, value $863.52 → $854.58 (-$8.94).
- **crypto**: no trade, stays in CASH.
- **sentiment**: no trades, no position changes, still frozen in CASH.
- **Cycle cadence**: 49 commits in 24h. One gap of ~5h11m (12-08 19:14 → 12-09 00:25 UTC). Checked GitHub Actions run history: the prior run completed successfully after ~5.7h (hits the long-running job's practical ceiling), and the next scheduled run queued ~5h later — this matches the throttled-cron-queue pattern the workflow's own comments describe, and matches the gap sizes seen on other days this week. Not a failure.

## Needs a look
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~88 days), far past the bot's normal hold window — known unresolved bug, unchanged.
- **scalper equity** ($487.93) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~50 days stale.
- `data/exit_audit.jsonl` has no new entries since 2026-09-10 (47 lines) — ~90 days stale, unchanged.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives, not part of this repo's current fleet.
