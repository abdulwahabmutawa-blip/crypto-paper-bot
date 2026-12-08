# Fleet Status — 2026-12-08 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade (regime: CHOP, BTC below 200d MA) | $1,027.21 |
| meanrev | JPM | No trade; new daily mark landed for 12-07 | $863.52 (vs $871.53) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 8/10 seats | 39 round trips (2406→2445); 2 seats closed out, cash $0.00→$91.68 | $493.57 (vs $501.19) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~49d stale) | n/a |

## Changed
- **scalper**: 39 round trips closed/opened over the last 24h; net 2 seats freed (10/10 → 8/10), cash up to $91.68. Equity $501.19 → $493.57 (-$7.62). TVKUSDT seat still stuck open underneath.
- **meanrev**: no trade, still holding JPM (2.7432 units); a new daily mark posted for 12-07 (value $871.53 → $863.52) after the prior digest's "no mark since 12-04" note.
- **crypto**: no trade, stays in CASH — regime read is CHOP (BTC below its 200-day MA).
- **sentiment**: no trades, no position changes, still frozen in CASH.
- **Cycle cadence**: 45 commits in 24h, mostly normal ~13-20 min spacing, but one gap of ~525 min (~8.75h) between 2026-12-07 17:44 and 2026-12-08 02:29 UTC — notably larger than the fleet's usual scheduling variance. Cause not confirmed from repo data alone (GitHub Actions run history lookup did not return in time).

## Needs a look
- **Cycle gap 12-07 17:44 → 12-08 02:29 UTC (~8.75h)**: largest gap seen in recent digests; worth checking the Actions run log directly for a skipped/failed run.
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~87 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper equity** ($493.57) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~49 days stale.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~89 days stale, unchanged.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others (congress, hunter, analyst, hypecrypto, commodity, allweather, scholar) are retired/frozen archives.
