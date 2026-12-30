# Fleet Status — 2026-12-30 UTC

| Bot | Holds | Window change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged (CHOP regime) | $1,027.21 |
| meanrev | HD | No trade; price drift only | $864.34 (vs $867.58) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 9/10 seats | 10/10→9/10; cash $0→$36.65; ~15 round trips closed/opened | $428.51 (vs $436.11) |
| smallwins lab (research sim, no capital) | — | Open obs 466→427; runs 8,842→8,918 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, still stale | n/a |

## Changed
- **scalper**: seats 10/10 → 9/10, cash $0.00 → $36.65. Closed (last 24h): ZAMAUSDT×2, EWYBUSDT, WIFUSDT, GENIUSUSDT, INTCBUSDT, JSTUSDT, STRKUSDT, BOMEUSDT, MMTUSDT, HYPEUSDT, NBISBUSDT, 币安人生USDT, FILUSDT. Opened: BTCUSDT, XRPUSDT, SPCXBUSDT, ZECUSDT, KORUBUSDT, BOMEUSDT, BMTUSDT, TAOUSDT. Equity $436.11 → $428.51 (-$7.60).
- **TVKUSDT** still the same stuck open seat, open since 2026-09-12 (109 days).
- **smallwins**: open observations 466 → 427 (-39, net of resolutions); runs 8,842 → 8,918 (+76).
- **crypto, sentiment**: no position changes. **meanrev**: still holding HD, no trade, value moved only with price.
- Cycle cadence: 78 commits reachable over full 24h window (clone depth extended to confirm), ~13-17 min apart, with two gaps — 115 min (12-29 06:02→07:57) and 152 min (12-29 15:24 jump from a lower-frequency stretch). No error/fail/skip/exception terms in any commit message.
- `btc_execution_watch`: still NO_TRADE/observation-only, latest sample 2026-12-30 04:44 UTC, nothing qualified.

## Needs a look
- **scalper equity** ($428.51) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 2026-10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`, scan 2026-10-20T16:09) and `data/social_radar_state.json` (last scan 2026-10-20T16:10): both ~70 days stale, unchanged.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
