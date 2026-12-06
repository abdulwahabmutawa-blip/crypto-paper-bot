# Fleet Status — 2026-12-06 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade | $1,027.21 |
| meanrev | JPM | No trade; no new daily mark (weekend, data as of 12-04) | $871.53 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 1 round trip TARGET, 1 STOP (net −$0.23); 9 new entries opened | $490.56 (vs $492.46) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~47d stale) | n/a |

## Changed
- **scalper**: seats jumped from 1/10 to 10/10 filled — 9 fresh entries opened over the last 24h (TRXUSDT, PYTHUSDT, SUSDT, MEGAUSDT, NIGHTUSDT, RWUSDUSDT, APTUSDT, MAGICUSDT, ESPUSDT), plus 1 TARGET and 1 STOP closed (net −$0.23). The stuck TVKUSDT seat is still open underneath.
- **meanrev**: no trade, still holding JPM; no new daily mark since 12-04 (weekend, equity markets closed).
- **crypto, sentiment**: no trades, no position changes.
- Cycle cadence: 50 commits in 24h, roughly every ~15–20 min, with gaps of 202 min and 37 min — within normal range.

## Needs a look
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~85 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper equity** ($490.56) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~47 days stale.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~87 days stale.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others (congress, hunter, analyst, hypecrypto, commodity, allweather, scholar) are retired/frozen archives.
