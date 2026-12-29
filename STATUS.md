# Fleet Status — 2026-12-29 UTC

| Bot | Holds | Window change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | No trade; price data refreshed 12-24→12-28 | $867.58 (vs $870.20) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 4→10 seats filled; cash $234.31→$0, equity flat | $436.11 (vs $436.13) |
| smallwins lab (research sim, no capital) | — | Open observations 452→466; runs 8,793→8,842 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, still stale | n/a |

## Changed
- **scalper**: seats 4/10 → 10/10 (fully deployed, cash $234.31 → $0.00). Closed: EULUSDT. Opened: RWUSDUSDT, INTCBUSDT, MONUSDT, SFPUSDT, ERAUSDT, EWYBUSDT, PENDLEUSDT. Equity $436.13 → $436.11 (-$0.02, flat).
- **TVKUSDT** still the same stuck entry, open since 2026-09-12 (~3.5 months).
- **smallwins**: open observations 452 → 466 (+14); runs 8,793 → 8,842 (+49).
- **crypto, meanrev, sentiment**: no position changes.
- Cycle cadence: 50 commits reachable, mostly 13-17 min apart, except two gaps — 206 min (12-28 15:31→18:57) and 114 min (12-29 00:29→02:23). No error/fail/skip/exception terms in any commit message; `bot.yml` documents GitHub throttling scheduled-run starts hard (median ~263 min between accepted starts, job runs as a long loop once started), so gaps of this size are consistent with known behavior, not a new fault.
- `btc_execution_watch`: still NO_TRADE/observation-only, latest sample 04:53:53 UTC, nothing qualified.

## Needs a look
- **This checkout's git history only reaches back to 2026-12-28 11:05 UTC** (shallow clone, 50-commit depth) — ~18h, not the full 24h this digest covers.
- **scalper equity** ($436.11) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 2026-10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`) and `data/social_radar_state.json`: both still last-dated 2026-10-20 — ~70 days stale, unchanged.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
