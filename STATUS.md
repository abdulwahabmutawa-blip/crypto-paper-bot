# Fleet Status — 2026-12-20 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | XOM | No trade; still holding XOM (entered 12-16); mark-to-market stale (weekend) | $834.94 (as of 12-18 close; data_asof unchanged) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 24 round trips closed (trades 2,635→2,659); equity down | $467.12 (vs $471.85) |
| smallwins lab (research sim, no capital) | — | 62 new observations opened (523→585 open) | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged | n/a |

## Changed
- **scalper**: 24 exits closed this window (trades 2,635→2,659; runs →7,998); equity $471.85 → $467.12. Seats stayed 10/10.
- **smallwins**: 62 new open observations logged (523→585); resolved count holds at capped 20,000.
- **crypto, meanrev, sentiment**: no position changes — crypto/sentiment flat in CASH, meanrev still holding XOM from 12-16.
- Cycle cadence: 50 cycle commits across the 24h window, ~16 min apart average, max gap 18 min — no missed or failed cycles detected.

## Needs a look
- **scalper equity** ($467.12) continues trending down, still below its R1 hard-stop reference floor ($750 per prior notes) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **meanrev**: `data_asof` is 2026-12-18 (two days stale) — expected over the 12-19/12-20 weekend market closure, not a bot error, but mark-to-market value shown is as of Friday's close.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`): still timestamped 2026-10-20T16:09 UTC — now ~61 days stale.
- `data/exit_audit.jsonl`: no new entries in the window (last real entry still 2026-09-09/10) — long-standing staleness, unchanged.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and the actual cycle commits, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities (Watcher, smallwins lab, social radar, btc_execution_watch). Other named state files (congress, commodity, allweather, hunter, hypecrypto, analyst, scholar, stock) exist but had zero cycle commits touch them this window — frozen/archived per CLAUDE.md, not part of the live fleet. Worth updating the scheduled task's prompt to match.
