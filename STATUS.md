# Fleet Status — 2026-12-19 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | XOM | No trade; still holding XOM bought 12-16; mark-to-market only | $834.94 (vs $812.69) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 11 round trips closed (2,617→2,628) | $468.68 (vs $461.95) |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, ~60d stale | n/a |

## Changed
- **crypto, sentiment**: no position changes this window — both flat in CASH.
- **meanrev**: no trade; XOM position (entered 12-16) unchanged; mark-to-market moved $812.69 → $834.94 on price alone.
- **scalper**: 11 round-trip exits closed (trades 2,617 → 2,628; runs 7,823 → 7,911); equity $461.95 → $468.68. Seats stayed 10/10.
- **Cycle cadence**: 89 cycle commits across the full 24h window, ~16 min apart on average, no gap over 30 min — normal, no missed or failed cycles detected.

## Needs a look
- **scalper equity** ($468.68) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~60 days stale.
- `data/exit_audit.jsonl`: no new entries in the visible 24h window (last entry still dated 2026-09-10/11; file last touched 12-18 02:31, just outside this window) — consistent with long-standing staleness noted previously.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher. The other named state files (congress, commodity, allweather, hunter, hypecrypto, analyst, scholar, stock, lottery) exist in the repo but had zero trading-cycle commits touch them in the 24h window — frozen/archived, per CLAUDE.md. They got a one-time static-copy refresh into `docs/` on 12-18 15:26 UTC (not new trades).
