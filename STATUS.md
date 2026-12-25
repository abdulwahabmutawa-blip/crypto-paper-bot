# Fleet Status — 2026-12-25 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | No trade; value drifted | $870.20 (vs $866.88) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 9/10 seats turned over again; equity down slightly | $462.04 (vs $462.62) |
| smallwins lab (research sim, no capital) | — | Open observations 412→543; runs 8,416→8,505 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged | n/a |

## Changed
- **scalper**: 9 of 10 seats rotated again this window; only **TVKUSDT** survives from before (still the same stuck entry, open since 09-12). Equity $462.62 → $462.04 (-$0.58).
- **smallwins**: open observations 412 → 543 (+131); runs 8,416 → 8,505 (+89); resolved stays capped at 20,000.
- **meanrev**: no trade; mark-to-market drift only, $866.88 → $870.20.
- **crypto, sentiment**: no position changes — both flat/CASH.
- Cycle cadence: 50 cycle commits across the 24h window (~16-17 min apart). One gap of **~56 min** (12-24 16:30→17:26 UTC, ~3 missed cycles). No error/exception/skip terms in any commit message.

## Needs a look
- **One cycle gap today**, ~56 min (ending 17:26 UTC 12-24) — larger than yesterday's 46 min gap; cause unknown from commit log alone, no error text.
- **scalper's TVKUSDT position** (shape "surge") still open since **2026-09-12** — now over 3.5 months — against the bot's stated +3%/-3%/24h protocol. Still stuck, not resolved.
- **scalper equity** ($462.04) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`) and `data/social_radar_state.json`: both still last-dated 2026-10-20 — ~66 days stale, unchanged.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
