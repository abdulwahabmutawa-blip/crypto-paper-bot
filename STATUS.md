# Fleet Status — 2026-12-05 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade | $1,027.21 |
| meanrev | JPM | No trade; daily mark fell | $871.53 (vs $880.40) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 1/10 seats | 8 round trips closed (4 TARGET, 4 STOP), 8 new entries opened | $492.46 (vs $493.41) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~46d stale) | n/a |

## Changed
- **scalper**: back to normal cycling after yesterday's stall — 8 round trips closed (4 TARGET, 4 STOP, net −$0.95) and 8 fresh entries opened over the last 24h. Seats still only 1/10 filled (same stuck TVKUSDT).
- **meanrev**: no trade, still holding JPM; daily mark $880.40 → $871.53 (benchmark also down, $984.38 → $969.90).
- **crypto, sentiment**: no trades, no position changes.
- Cycle cadence: 50 commits in 24h, roughly every 15–20 min, with two gaps — 198 min (13:59→17:16 UTC Dec 4) and 73 min (22:51→00:04 UTC Dec 4/5). No gap anywhere near yesterday's 10h stall.

## Needs a look
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~84 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper 9 of 10 seats empty**: only 1 seat occupied despite active cycling; unconfirmed from data alone whether this is by design (risk-gated) or a fill issue.
- **scalper equity** ($492.46) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~46 days stale.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~86 days stale.
- Two cycle gaps noted above (198 min, 73 min) — within normal range but worth watching if they recur or grow.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives.
