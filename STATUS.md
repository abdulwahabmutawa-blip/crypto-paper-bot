# Fleet Status — 2026-12-07 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade (regime: CHOP, BTC below 200d MA) | $1,027.21 |
| meanrev | JPM | No trade; no new daily mark since 12-04 (weekend into Monday pre-open) | ~$871.53 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 27 new round trips (2379→2406); seat backfilled to fully seated, cash $45.61→$0.00 | $501.19 (vs $490.56) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~48d stale) | n/a |

## Changed
- **scalper**: 27 round trips closed/opened over the last 24h, last seat filled (9/10 → 10/10, cash down to $0.00). Equity $490.56 → $501.19 (+$10.63). TVKUSDT seat still stuck open underneath.
- **meanrev**: no trade, still holding JPM (2.7432 units @ ~$317.71); no new daily mark since Friday 12-04 close (weekend + pre-open Monday).
- **crypto**: no trade, stays in CASH — regime read is CHOP (BTC below its 200-day MA).
- **sentiment**: no trades, no position changes, still frozen in CASH.
- Cycle cadence: 50 commits in 24h, normal ~13–20 min spacing; two gaps (185 min, 149 min) — within the fleet's known GitHub-scheduling variance, no RED FLAG / state-preflight failures.

## Needs a look
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~86 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper equity** ($501.19) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~48 days stale; `social_radar_state.json` shows the same last-scan date.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~88 days stale, unchanged.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others (congress, hunter, analyst, hypecrypto, commodity, allweather, scholar) are retired/frozen archives.
