# Fleet Status — 2026-12-11 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | JPM | No trade; daily mark fell for 12-10 | $831.53 (vs $857.70) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 2/10 seats | 10 round trips closed; seats fell 10/10 → 2/10 | $488.67 (vs $489.14) |
| Watcher (sentinel, no capital) | — | Grok risk scan still not refreshed (~51d stale) | n/a |

## Changed
- **scalper**: 10 round-trip exits this window (4 TARGET, 3 STOP, 3 TIME). Two closed individually (CHIP 05:51, CKB 06:44, both TARGET); the other 8 closed in one batch at 17:58:14 UTC (BNB/BTTC/EWY via TIME, DODO/EUL/CHIP via STOP, SPCX/KITE via TARGET) and weren't refilled. Open seats: TVKUSDT (stuck, unchanged) and RWUSDUSDT (opened 12-10 02:53). Equity $489.14 → $488.67 (−$0.47).
- **meanrev**: no trade, still holding JPM (2.7432 units); daily mark for 12-10 posted, value $857.70 → $831.53 (−$26.17).
- **crypto**, **sentiment**: no trades, no position changes, values unchanged.
- **Cycle cadence**: the Actions job (long-running loop, per `bot.yml`'s own notes on GitHub's cron-queue throttling) ran 05:20→08:35 UTC and 18:01→23:38 UTC on 12-10, gap 08:35→17:57 (~9.4h). Checked workflow runs directly: both jobs completed successfully — this is the same documented queue-throttling pattern as the last two days, not a failure.

## Needs a look
- **scalper seats dropped to 2/10** after the 17:58 UTC batch close (8 seats) — none refilled since. Not necessarily broken, but worth checking the next cycle actually opens new positions.
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~90 days) — known unresolved bug, unchanged.
- **scalper equity** ($488.67) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~51 days (1231h) stale.
- `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~92 days stale, unchanged.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives, not part of this repo's current fleet.
