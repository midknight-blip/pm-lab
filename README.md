# pm-lab

Read-only test of two ideas on Kalshi and Polymarket. No money is involved. Updated automatically — last update 2026-12-07T10:23:07Z.

1. **Arbitrage:** do the two sites ever price the same event so that buying both sides locks in a profit after fees?
2. **Forecasting:** can Claude's researched probabilities beat the market price?

## Health

- Last scan: 2026-12-07T10:23:05Z — 246 of 246 pairs priced
- Scans in the last 24h: 4 (GitHub runs these roughly every 15 min; 60-96 is normal), errors: 0
- Last market list refresh: 2026-12-07T08:22:47Z — Kalshi 133285 markets, Polymarket 21990 yes/no markets, 250 matched pairs

## Arbitrage test

Running since 2026-10-14. 1008 scans so far. A pair counts as positive when buying both sides costs less than $1 after fees, at the best available price.

- Positive pairs ruled out as different bets after reading the rules: 330
- Positive pairs still in play: **528** (confirmed same bet: 30, not yet checked: 448)
- Scans with at least one positive pair: 1007

| Pair (Kalshi / Polymarket) | Checked | Best | Median | Times seen | Max size | Days left | Best yearly |
|---|---|---|---|---|---|---|---|
| KXBELGIANPLGAME-26OCT24RAFCRCH-RAFC /  | no | +98.8¢ | +53.4¢ | 6 | 50 | 0 | >999% |
| KXCBDECISIONNZ-26OCT27-H25P /  | unsure | +98.0¢ | +68.9¢ | 369 | 50 | 0 | >999% |
| KXBUNDESLIGASCORE-26OCT30SVEM05-SVE5M051 /  | unsure | +98.0¢ | +84.6¢ | 3 | 50 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26NOV07BRCNOR-BRC /  | unsure | +97.7¢ | +2.2¢ | 14 | 50 | 0 | >999% |
| KXAFCCLGAME-26NOV02WASQUW-WAS /  | unsure | +96.8¢ | +82.0¢ | 5 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26DEC04AASFAI-AAS /  | no | +95.0¢ | +95.0¢ | 1 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26OCT19FAYAAS-FAY /  | unsure | +93.7¢ | +57.2¢ | 24 | 50 | 0 | >999% |
| KXDFBPOKALSCORE-26OCT27BOCM05-BOC5M051 /  | unsure | +91.7¢ | +21.1¢ | 3 | 1 | 0 | >999% |
| #2 US Netflix Movie this week? The Super Mari / Will "The Super Mario Galaxy Movie" be the #2 | no | +89.8¢ | +89.7¢ | 3 | 50 | 2 | >999% |
| KXEFLCHAMPIONSHIPGAME-26DEC05BRCSWA-BRC /  | no | +87.4¢ | +87.4¢ | 1 | 50 | 0 | >999% |

- Fast-check sessions (every 15 sec): 45 run, 629 positive spreads seen; typical one lasted 735 sec, longest 120.0 min
- Same-site bundles in the last 3 days: 90. These only work if the listed outcomes cover every possibility, which still needs checking. Top ones:
  - polymarket: GPU rental prices (RTX 6000) end of December 2026? $1.25-$1.50 — 2 outcomes, +4.0¢ per $1
  - polymarket: Oscars 2027: Best Animated Short Film Winner With Tapes and Toasts in  — 11 outcomes, +4.0¢ per $1
  - polymarket: NFL Regular Season Completion Percentage Leader (2026) Joe Burrow — 13 outcomes, +4.0¢ per $1
  - polymarket: November Inflation US - Annual 3.8% — 4 outcomes, +4.0¢ per $1
  - polymarket: Argentina Official USD Exchange Rate end of 2026? 1450.00–1499.99 — 2 outcomes, +3.9¢ per $1

## Forecast test

- Forecasts made: 135, settled: 113, still open: 22
- Accuracy score (lower is better): Claude 0.169, market 0.118 → so far the market is more accurate; gap +0.051 (± 0.015). Needs ~100 settled before this means much.
- Paper bets (when Claude disagreed by 5+ points): 79 bets, $25.20 staked, result $-3.05 (-12%)

---
How it works: `src/` has the code, `arb/` and `forecast/` hold the data. See `CHECKIN.md` for what the twice-weekly Claude check-in does.
