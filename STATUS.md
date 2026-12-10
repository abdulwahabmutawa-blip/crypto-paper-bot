# Fleet Status — 2026-12-10 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, still in CASH since 11-12 | $1,027.21 |
| meanrev | JPM | No trade; mark ticked up for 12-09 | $857.70 (vs $854.58) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | ~8 TARGET + 4 STOP exits; seats stayed 10/10 | $489.14 (vs $487.93) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~51d stale) | n/a |

## Changed
- **scalper**: ~12 round trips closed over the last 24h (8 TARGET, 4 STOP by entry timestamp); seats stayed full at 10/10. Equity $487.93 → $489.14 (+$1.21). TVKUSDT seat still stuck open underneath (unchanged).
- **meanrev**: no trade, still holding JPM (2.7432 units); daily mark posted for 12-09, value $854.58 → $857.70 (+$3.12).
- **crypto**, **sentiment**: no trades, no position changes.
- **Cycle cadence**: cycles ran every ~17-18 min from 02:58→05:02 UTC and 11:52→17:28 UTC on 12-09, with a ~9.5h gap between (17:28 UTC 12-09 → 02:58 UTC 12-10) — wider than the ~5.2h gap seen the day before. Checked GitHub Actions: no failed runs — `paper-trade-cycle` completed successfully at 11:47Z, then the next run only started at 02:52Z. Same queued-cron pattern as yesterday's note, just a longer gap this time.

## Needs a look
- **Cycle gap above (9.5h)**: bigger than recent days' gaps. Runs aren't failing, but equity bots went that long without a cycle — worth confirming the cron schedule hasn't drifted.
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~89 days) — known unresolved bug, unchanged.
- **scalper equity** ($489.14) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~51 days stale.
- `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~91 days stale, unchanged.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives, not part of this repo's current fleet.
