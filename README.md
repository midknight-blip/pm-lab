# pm-lab

Read-only test of two ideas on Kalshi and Polymarket. No money is involved. Updated automatically — last update 2026-12-26T21:56:54Z.

1. **Arbitrage:** do the two sites ever price the same event so that buying both sides locks in a profit after fees?
2. **Forecasting:** can Claude's researched probabilities beat the market price?

## Health

- Last scan: 2026-12-26T21:05:47Z — 216 of 248 pairs priced
- Scans in the last 24h: 5 (GitHub runs these roughly every 15 min; 60-96 is normal), errors: 0
- Last market list refresh: 2026-12-26T21:56:54Z — Kalshi 155857 markets, Polymarket 23206 yes/no markets, 250 matched pairs

## Arbitrage test

Running since 2026-10-14. 1069 scans so far. A pair counts as positive when buying both sides costs less than $1 after fees, at the best available price.

- Positive pairs ruled out as different bets after reading the rules: 350
- Positive pairs still in play: **598** (confirmed same bet: 33, not yet checked: 494)
- Scans with at least one positive pair: 1068

| Pair (Kalshi / Polymarket) | Checked | Best | Median | Times seen | Max size | Days left | Best yearly |
|---|---|---|---|---|---|---|---|
| KXBELGIANPLGAME-26OCT24RAFCRCH-RAFC /  | no | +98.8¢ | +53.4¢ | 6 | 50 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26DEC19BRCCAR-BRC /  | unsure | +98.8¢ | +98.8¢ | 1 | 50 | 0 | >999% |
| KXCBDECISIONNZ-26OCT27-H25P /  | unsure | +98.0¢ | +68.9¢ | 369 | 50 | 0 | >999% |
| KXBUNDESLIGASCORE-26OCT30SVEM05-SVE5M051 /  | unsure | +98.0¢ | +84.6¢ | 3 | 50 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26NOV07BRCNOR-BRC /  | unsure | +97.7¢ | +2.2¢ | 14 | 50 | 0 | >999% |
| KXAFCCLGAME-26NOV02WASQUW-WAS /  | unsure | +96.8¢ | +82.0¢ | 5 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26DEC04AASFAI-AAS /  | unsure | +95.0¢ | +95.0¢ | 1 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26OCT19FAYAAS-FAY /  | unsure | +93.7¢ | +57.2¢ | 24 | 50 | 0 | >999% |
| KXDFBPOKALSCORE-26OCT27BOCM05-BOC5M051 /  | unsure | +91.7¢ | +21.1¢ | 3 | 1 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26DEC05BRCSWA-BRC /  | unsure | +87.4¢ | +87.4¢ | 1 | 50 | 0 | >999% |

- Fast-check sessions (every 15 sec): 63 run, 847 positive spreads seen; typical one lasted 930 sec, longest 120.0 min
- Same-site bundles in the last 3 days: 56. These only work if the listed outcomes cover every possibility, which still needs checking. Top ones:
  - polymarket: Oscars 2027: Best Animated Short Film Winner Saba — 5 outcomes, +3.9¢ per $1
  - polymarket: Critics Choice Awards 2027: Best Supporting Actress Winner Anne Hathaw — 5 outcomes, +3.8¢ per $1
  - polymarket: Pro Football: 2026-27 QBR Leader Cam Ward — 2 outcomes, +3.8¢ per $1
  - kalshi: Cleveland vs Baltimore: Most Rushing Yards — 5 outcomes, +3.8¢ per $1
  - polymarket: UFC: Who will Carlos Ulberg fight next? Magomed Ankalaev — 4 outcomes, +3.7¢ per $1

## Forecast test

- Forecasts made: 187, settled: 147, still open: 41
- Accuracy score (lower is better): Claude 0.182, market 0.115 → so far the market is more accurate; gap +0.067 (± 0.015). Needs ~100 settled before this means much.
- Paper bets (when Claude disagreed by 5+ points): 105 bets, $31.17 staked, result $-6.26 (-20%)

---
How it works: `src/` has the code, `arb/` and `forecast/` hold the data. See `CHECKIN.md` for what the twice-weekly Claude check-in does.
