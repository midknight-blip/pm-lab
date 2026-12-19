# pm-lab

Read-only test of two ideas on Kalshi and Polymarket. No money is involved. Updated automatically — last update 2026-12-19T16:01:15Z.

1. **Arbitrage:** do the two sites ever price the same event so that buying both sides locks in a profit after fees?
2. **Forecasting:** can Claude's researched probabilities beat the market price?

## Health

- Last scan: 2026-12-19T14:28:05Z — 240 of 242 pairs priced
- Scans in the last 24h: 5 (GitHub runs these roughly every 15 min; 60-96 is normal), errors: 0
- Last market list refresh: 2026-12-19T12:19:50Z — Kalshi 169134 markets, Polymarket 22411 yes/no markets, 250 matched pairs

## Arbitrage test

Running since 2026-10-14. 1037 scans so far. A pair counts as positive when buying both sides costs less than $1 after fees, at the best available price.

- Positive pairs ruled out as different bets after reading the rules: 347
- Positive pairs still in play: **578** (confirmed same bet: 30, not yet checked: 483)
- Scans with at least one positive pair: 1036

| Pair (Kalshi / Polymarket) | Checked | Best | Median | Times seen | Max size | Days left | Best yearly |
|---|---|---|---|---|---|---|---|
| KXBELGIANPLGAME-26OCT24RAFCRCH-RAFC /  | no | +98.8¢ | +53.4¢ | 6 | 50 | 0 | >999% |
| Bristol City vs Cardiff Bristol City / Will Cardiff City FC win on 2026-12-19? | no | +98.8¢ | +98.8¢ | 1 | 50 | 0 | >999% |
| KXCBDECISIONNZ-26OCT27-H25P /  | unsure | +98.0¢ | +68.9¢ | 369 | 50 | 0 | >999% |
| KXBUNDESLIGASCORE-26OCT30SVEM05-SVE5M051 /  | unsure | +98.0¢ | +84.6¢ | 3 | 50 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26NOV07BRCNOR-BRC /  | unsure | +97.7¢ | +2.2¢ | 14 | 50 | 0 | >999% |
| KXAFCCLGAME-26NOV02WASQUW-WAS /  | unsure | +96.8¢ | +82.0¢ | 5 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26DEC04AASFAI-AAS /  | unsure | +95.0¢ | +95.0¢ | 1 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26OCT19FAYAAS-FAY /  | unsure | +93.7¢ | +57.2¢ | 24 | 50 | 0 | >999% |
| KXDFBPOKALSCORE-26OCT27BOCM05-BOC5M051 /  | unsure | +91.7¢ | +21.1¢ | 3 | 1 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26DEC05BRCSWA-BRC /  | unsure | +87.4¢ | +87.4¢ | 1 | 50 | 0 | >999% |

- Fast-check sessions (every 15 sec): 57 run, 779 positive spreads seen; typical one lasted 870 sec, longest 120.0 min
- Same-site bundles in the last 3 days: 62. These only work if the listed outcomes cover every possibility, which still needs checking. Top ones:
  - polymarket: GPU rental prices (A100) end of December 2026? $1.00-$1.25 — 2 outcomes, +4.0¢ per $1
  - polymarket: GPU rental prices (RTX 6000) end of December 2026? $1.25-$1.50 — 2 outcomes, +4.0¢ per $1
  - polymarket: Oscars 2027: Best Documentary Short Film Winner Water Cooler — 6 outcomes, +4.0¢ per $1
  - polymarket: Grammys 2027: Best Progressive R&B Album Winner PHOLKS - Leon Thomas — 3 outcomes, +4.0¢ per $1
  - polymarket: How many votes will Hakeem Jeffries get on first ballot? 255-259 — 2 outcomes, +4.0¢ per $1

## Forecast test

- Forecasts made: 170, settled: 142, still open: 28
- Accuracy score (lower is better): Claude 0.181, market 0.111 → so far the market is more accurate; gap +0.069 (± 0.015). Needs ~100 settled before this means much.
- Paper bets (when Claude disagreed by 5+ points): 101 bets, $30.01 staked, result $-7.05 (-24%)

---
How it works: `src/` has the code, `arb/` and `forecast/` hold the data. See `CHECKIN.md` for what the twice-weekly Claude check-in does.
