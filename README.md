# pm-lab

Read-only test of two ideas on Kalshi and Polymarket. No money is involved. Updated automatically — last update 2026-12-04T07:15:11Z.

1. **Arbitrage:** do the two sites ever price the same event so that buying both sides locks in a profit after fees?
2. **Forecasting:** can Claude's researched probabilities beat the market price?

## Health

- Last scan: 2026-12-04T07:15:09Z — 238 of 246 pairs priced
- Scans in the last 24h: 2 (GitHub runs these roughly every 15 min; 60-96 is normal), errors: 0
- Last market list refresh: 2026-12-03T07:33:20Z — Kalshi 147995 markets, Polymarket 20455 yes/no markets, 250 matched pairs

## Arbitrage test

Running since 2026-10-14. 998 scans so far. A pair counts as positive when buying both sides costs less than $1 after fees, at the best available price.

- Positive pairs ruled out as different bets after reading the rules: 330
- Positive pairs still in play: **505** (confirmed same bet: 30, not yet checked: 425)
- Scans with at least one positive pair: 997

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

- Fast-check sessions (every 15 sec): 43 run, 618 positive spreads seen; typical one lasted 690 sec, longest 120.0 min
- Same-site bundles in the last 3 days: 37. These only work if the listed outcomes cover every possibility, which still needs checking. Top ones:
  - polymarket: Grammys 2027: Best Latin Song Winner Hasta Jesus Tuvo Un Mal Dia - CA7 — 3 outcomes, +3.9¢ per $1
  - polymarket: World Happiness Report 2027: last country Afghanistan — 6 outcomes, +3.7¢ per $1
  - polymarket: Pro Football: 2026-27 Receiving Yards Leader CeeDee Lamb — 6 outcomes, +3.6¢ per $1
  - polymarket: Grammys 2027: Best Reggae Album Winner Exile - Chronixx — 5 outcomes, +3.5¢ per $1
  - polymarket: Grammys 2027: Best Dance Pop Recording Winner Life Boat. - RAYE — 3 outcomes, +3.4¢ per $1

## Forecast test

- Forecasts made: 135, settled: 108, still open: 29
- Accuracy score (lower is better): Claude 0.159, market 0.108 → so far the market is more accurate; gap +0.051 (± 0.015). Needs ~100 settled before this means much.
- Paper bets (when Claude disagreed by 5+ points): 76 bets, $24.87 staked, result $-3.70 (-15%)

---
How it works: `src/` has the code, `arb/` and `forecast/` hold the data. See `CHECKIN.md` for what the twice-weekly Claude check-in does.
