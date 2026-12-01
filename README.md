# pm-lab

Read-only test of two ideas on Kalshi and Polymarket. No money is involved. Updated automatically — last update 2026-12-01T00:19:14Z.

1. **Arbitrage:** do the two sites ever price the same event so that buying both sides locks in a profit after fees?
2. **Forecasting:** can Claude's researched probabilities beat the market price?

## Health

- Last scan: 2026-11-30T22:00:11Z — 245 of 249 pairs priced
- Scans in the last 24h: 2 (GitHub runs these roughly every 15 min; 60-96 is normal), errors: 0
- Last market list refresh: 2026-11-30T08:31:30Z — Kalshi 146091 markets, Polymarket 21524 yes/no markets, 250 matched pairs

## Arbitrage test

Running since 2026-10-14. 994 scans so far. A pair counts as positive when buying both sides costs less than $1 after fees, at the best available price.

- Positive pairs ruled out as different bets after reading the rules: 326
- Positive pairs still in play: **496** (confirmed same bet: 28, not yet checked: 420)
- Scans with at least one positive pair: 993

| Pair (Kalshi / Polymarket) | Checked | Best | Median | Times seen | Max size | Days left | Best yearly |
|---|---|---|---|---|---|---|---|
| KXBELGIANPLGAME-26OCT24RAFCRCH-RAFC /  | no | +98.8¢ | +53.4¢ | 6 | 50 | 0 | >999% |
| KXCBDECISIONNZ-26OCT27-H25P /  | unsure | +98.0¢ | +68.9¢ | 369 | 50 | 0 | >999% |
| KXBUNDESLIGASCORE-26OCT30SVEM05-SVE5M051 /  | unsure | +98.0¢ | +84.6¢ | 3 | 50 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26NOV07BRCNOR-BRC /  | unsure | +97.7¢ | +2.2¢ | 14 | 50 | 0 | >999% |
| KXAFCCLGAME-26NOV02WASQUW-WAS /  | unsure | +96.8¢ | +82.0¢ | 5 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26OCT19FAYAAS-FAY /  | unsure | +93.7¢ | +57.2¢ | 24 | 50 | 0 | >999% |
| KXDFBPOKALSCORE-26OCT27BOCM05-BOC5M051 /  | unsure | +91.7¢ | +21.1¢ | 3 | 1 | 0 | >999% |
| KXAFCCLSCORE-26NOV03NUJSHP-NUJ0SHP1 /  | unsure | +87.4¢ | +42.8¢ | 8 | 50 | 0 | >999% |
| KXAFCCLGAME-26NOV02ITJAIN-ITJ /  | unsure | +81.2¢ | +6.7¢ | 18 | 50 | 0 | >999% |
| KXUECLSCORE-26NOV26BRICSU-BRI1CSU0 /  | no | +75.8¢ | +75.8¢ | 1 | 50 | 0 | >999% |

- Fast-check sessions (every 15 sec): 39 run, 591 positive spreads seen; typical one lasted 495 sec, longest 120.0 min
- Same-site bundles in the last 3 days: 121. These only work if the listed outcomes cover every possibility, which still needs checking. Top ones:
  - polymarket: Next Gemini Carbon (4.1+) released on...? December 17 — 15 outcomes, +4.0¢ per $1
  - polymarket: #1 Searched TV Show on Google 2026? Stranger Things — 34 outcomes, +4.0¢ per $1
  - polymarket: Grammys 2027: Best Progressive R&B Album Winner PHOLKS - Leon Thomas — 3 outcomes, +4.0¢ per $1
  - polymarket: Manchester United FC vs. Coventry City FC Coventry City FC — 2 outcomes, +3.9¢ per $1
  - polymarket: Pro Football: 2026-27 AP Comeback Player of the Year Winner Patrick Ma — 6 outcomes, +3.9¢ per $1

## Forecast test

- Forecasts made: 125, settled: 89, still open: 42
- Accuracy score (lower is better): Claude 0.175, market 0.110 → so far the market is more accurate; gap +0.066 (± 0.016). Needs ~100 settled before this means much.
- Paper bets (when Claude disagreed by 5+ points): 66 bets, $21.30 staked, result $-5.06 (-24%)

---
How it works: `src/` has the code, `arb/` and `forecast/` hold the data. See `CHECKIN.md` for what the twice-weekly Claude check-in does.
