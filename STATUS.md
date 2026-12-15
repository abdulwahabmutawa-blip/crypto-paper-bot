# Fleet Status — 2026-12-15 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | JPM | No trade; daily mark advanced (12-11 → 12-14 close) | $817.35 (vs $830.93) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 15 round trips closed (5 TARGET, 6 STOP, 4 TIME), net ≈ −$3.45 | $471.62 (vs $474.27) |
| Watcher (sentinel, no capital) | — | Grok risk scan still not refreshed (~55d stale) | n/a |

## Changed
- **scalper**: 15 round-trip exits — 5 TARGET, 6 STOP, 4 TIME; net pnl ≈ −$3.45. Seats stayed 10/10. Equity $474.27 → $471.62.
- **crypto**, **sentiment**: no trades, no position changes, values unchanged.
- **meanrev**: no trade; still holding JPM (2.7432 units). Daily mark moved from the 12-11 close ($830.93) to the 12-14 close ($817.35) — a mark update, not a new position.
- **Cycle cadence**: all commits in this window fall between 10:19–16:04 UTC on 12-14 (plus one unrelated `oracle` commit at 14:43 UTC — not part of the paper fleet). No fleet-cycle commit since **16:04 UTC Dec 14** — none in this digest's remaining ~13h window.

## Needs a look
- **Fleet cycle gap, worse than before**: last accepted GitHub Actions run (#1107) finished at 16:04:56 UTC Dec 14; no run has started since (~13h as of this digest, 05:13 UTC Dec 15). The workflow's own measured worst-case gap (documented in `bot.yml`) was 675 min (~11.25h) — this gap already exceeds that. Confirmed via `gh api .../actions/runs`: no run for `paper-trade-cycle` since #1107. Worth checking whether GitHub's scheduler is still queuing this workflow at all.
- **scalper equity** ($471.62) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~55 days stale.
- `data/exit_audit.jsonl` has no new entries since 2026-09-10 — unchanged, ~96 days stale.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives, not part of this repo's current fleet.
