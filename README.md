# pm-lab

Read-only test of two ideas on Kalshi and Polymarket. No money is involved. Updated automatically — last update 2026-12-18T02:00:39Z.

1. **Arbitrage:** do the two sites ever price the same event so that buying both sides locks in a profit after fees?
2. **Forecasting:** can Claude's researched probabilities beat the market price?

## Health

- Last scan: 2026-12-18T02:00:36Z — 237 of 237 pairs priced
- Scans in the last 24h: 5 (GitHub runs these roughly every 15 min; 60-96 is normal), errors: 0
- Last market list refresh: 2026-12-17T22:10:57Z — Kalshi 159027 markets, Polymarket 21217 yes/no markets, 250 matched pairs

## Arbitrage test

Running since 2026-10-14. 1030 scans so far. A pair counts as positive when buying both sides costs less than $1 after fees, at the best available price.

- Positive pairs ruled out as different bets after reading the rules: 347
- Positive pairs still in play: **561** (confirmed same bet: 30, not yet checked: 466)
- Scans with at least one positive pair: 1029

| Pair (Kalshi / Polymarket) | Checked | Best | Median | Times seen | Max size | Days left | Best yearly |
|---|---|---|---|---|---|---|---|
| KXBELGIANPLGAME-26OCT24RAFCRCH-RAFC /  | no | +98.8¢ | +53.4¢ | 6 | 50 | 0 | >999% |
| KXCBDECISIONNZ-26OCT27-H25P /  | unsure | +98.0¢ | +68.9¢ | 369 | 50 | 0 | >999% |
| KXBUNDESLIGASCORE-26OCT30SVEM05-SVE5M051 /  | unsure | +98.0¢ | +84.6¢ | 3 | 50 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26NOV07BRCNOR-BRC /  | unsure | +97.7¢ | +2.2¢ | 14 | 50 | 0 | >999% |
| KXAFCCLGAME-26NOV02WASQUW-WAS /  | unsure | +96.8¢ | +82.0¢ | 5 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26DEC04AASFAI-AAS /  | unsure | +95.0¢ | +95.0¢ | 1 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26OCT19FAYAAS-FAY /  | unsure | +93.7¢ | +57.2¢ | 24 | 50 | 0 | >999% |
| KXDFBPOKALSCORE-26OCT27BOCM05-BOC5M051 /  | unsure | +91.7¢ | +21.1¢ | 3 | 1 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26DEC05BRCSWA-BRC /  | unsure | +87.4¢ | +87.4¢ | 1 | 50 | 0 | >999% |
| KXAFCCLSCORE-26NOV03NUJSHP-NUJ0SHP1 /  | unsure | +87.4¢ | +42.8¢ | 8 | 50 | 0 | >999% |

- Fast-check sessions (every 15 sec): 55 run, 733 positive spreads seen; typical one lasted 1170 sec, longest 120.0 min
- Same-site bundles in the last 3 days: 47. These only work if the listed outcomes cover every possibility, which still needs checking. Top ones:
  - polymarket: GPU rental prices (A100) end of December 2026? $1.00-$1.25 — 2 outcomes, +4.0¢ per $1
  - polymarket: Grammys 2027: Best Progressive R&B Album Winner PHOLKS - Leon Thomas — 3 outcomes, +4.0¢ per $1
  - polymarket: How many votes will Hakeem Jeffries get on first ballot? 255-259 — 2 outcomes, +4.0¢ per $1
  - polymarket: How many different countries will Israel strike in 2026? 4 — 3 outcomes, +3.7¢ per $1
  - polymarket: 2027 Wisconsin Supreme Court Election Winner Pedro Colón — 2 outcomes, +3.7¢ per $1

## Forecast test

- Forecasts made: 170, settled: 138, still open: 32
- Accuracy score (lower is better): Claude 0.182, market 0.113 → so far the market is more accurate; gap +0.069 (± 0.015). Needs ~100 settled before this means much.
- Paper bets (when Claude disagreed by 5+ points): 98 bets, $29.32 staked, result $-6.34 (-22%)

---
How it works: `src/` has the code, `arb/` and `forecast/` hold the data. See `CHECKIN.md` for what the twice-weekly Claude check-in does.
