# Fleet Status — 2026-12-31 UTC

| Bot | Holds | Window change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | No trade; price drift only | $848.64 (vs $864.34) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 9/10→10/10; cash $36.65→$0.00 | $447.85 (vs $428.51) |
| smallwins lab (research sim, no capital) | — | Open obs 427→710; runs 8,918→8,985 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, still stale | n/a |

## Changed
- **scalper**: seats 9/10 → 10/10 (full), cash $36.65 → $0.00. Equity $428.51 → $447.85 (+$19.34).
- **TVKUSDT** still the same stuck open seat, open since 2026-09-12 (110 days).
- **smallwins**: open observations 427 → 710 (+283); runs 8,918 → 8,985 (+67).
- **crypto, sentiment, meanrev**: no trades. meanrev's value moved only with HD's price (stock history updates once/day, last close 2026-12-30).
- Cycle cadence: 50 commits in window, ~13-27 min apart, with one gap — 376 min / 6.3h (12-30 16:58→23:14 UTC). No error/fail/skip/exception terms in any commit message.
- `btc_execution_watch`: still NO_TRADE/observation-only, latest sample 2026-12-31 05:03 UTC, nothing qualified.

## Needs a look
- **scalper equity** ($447.85) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 2026-10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`, scan 2026-10-20T16:09) and `data/social_radar_state.json` (last scan 2026-10-20T16:10): both ~72 days stale, unchanged.
- **One 6.3h cron gap** (12-30 16:58→23:14 UTC) in an otherwise normal ~13-27 min cadence — no stated cause in commit messages.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
