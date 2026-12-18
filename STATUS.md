# Fleet Status — 2026-12-18 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | XOM | No trade; still holding XOM bought 12-16 | $812.69 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 18 round trips closed (2,599→2,617) | $461.95 (vs $466.14) |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, ~59d stale | n/a |

## Changed
- **crypto, meanrev, sentiment**: no position changes this window. meanrev's XOM position (entered 12-16) is unchanged; mark-to-market moved $790.77 → $812.69 on price alone.
- **scalper**: 18 round-trip exits closed (round_trips 2,599 → 2,617); equity $466.14 → $461.95. Seats stayed 10/10.
- **Cycle cadence**: 49 cycle commits across the visible window, every ~17 min on average, max gap 30 min — normal, no missed or failed cycles detected.

## Needs a look
- **Limited visibility**: git history only reaches back to 2026-12-17 14:50 UTC (shallow clone depth), not the full 24h — activity before that time could not be checked this run.
- **scalper equity** ($461.95) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~59 days stale.
- `data/exit_audit.jsonl`: no new entries in the visible window — consistent with the long-standing staleness noted previously.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher. The other named state files (congress, commodity, allweather, hunter, hypecrypto, analyst) exist in the repo but had zero cycle commits touch them in the visible window — frozen/archived, per CLAUDE.md.
