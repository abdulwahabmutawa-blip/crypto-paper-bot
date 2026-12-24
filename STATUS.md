# Fleet Status — 2026-12-24 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | No trade; value drifted | $866.88 (vs $864.67) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 9/10 seats turned over; equity down slightly | $462.62 (vs $462.97) |
| smallwins lab (research sim, no capital) | — | Open observations 740→412; runs 8,328→8,416 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged | n/a |

## Changed
- **scalper**: 9 of 10 seats rotated in this window (new fills: RWUSD, LAYER, PEPE, ASTER, PROM, SPCXB, NBISB, DRAMB, PLUME); only TVKUSDT survives from before. Equity $462.97 → $462.62 (-$0.35).
- **smallwins**: open observations 740 → 412 (-328, net resolutions); runs 8,328 → 8,416 (+88); resolved stays capped at 20,000.
- **meanrev**: no trade; mark-to-market drift only, $864.67 → $866.88.
- **crypto, sentiment**: no position changes — both flat/CASH.
- Cycle cadence: 50 cycle commits across the 24h window (~16-17 min apart, consistent with the recent pattern despite the 20-min cron). One gap of 46 min (12-23 16:53→17:39 UTC, ~2 missed cycles). No error/exception/skip terms in any commit message.

## Needs a look
- **One cycle gap today**, ~46 min (ending 17:39 UTC) — cause unknown from commit log alone; no error text.
- **scalper's TVKUSDT position** (shape "surge") has been open since **2026-09-12** — over 3 months — against the bot's stated +3%/-3%/24h protocol. Looks stuck, not resolved.
- **scalper equity** ($462.62) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`) and `data/social_radar_state.json`: both still last-dated 2026-10-20 — ~65 days stale, unchanged.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
