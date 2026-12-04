# pm-lab

Read-only test of two ideas on Kalshi and Polymarket. No money is involved. Updated automatically — last update 2026-12-04T19:52:22Z.

1. **Arbitrage:** do the two sites ever price the same event so that buying both sides locks in a profit after fees?
2. **Forecasting:** can Claude's researched probabilities beat the market price?

## Health

- Last scan: 2026-12-04T16:03:42Z — 246 of 247 pairs priced
- Scans in the last 24h: 2 (GitHub runs these roughly every 15 min; 60-96 is normal), errors: 0
- Last market list refresh: 2026-12-04T08:00:31Z — Kalshi 155753 markets, Polymarket 20969 yes/no markets, 250 matched pairs

## Arbitrage test

Running since 2026-10-14. 999 scans so far. A pair counts as positive when buying both sides costs less than $1 after fees, at the best available price.

- Positive pairs ruled out as different bets after reading the rules: 330
- Positive pairs still in play: **507** (confirmed same bet: 30, not yet checked: 427)
- Scans with at least one positive pair: 998

| Pair (Kalshi / Polymarket) | Checked | Best | Median | Times seen | Max size | Days left | Best yearly |
|---|---|---|---|---|---|---|---|
| KXBELGIANPLGAME-26OCT24RAFCRCH-RAFC /  | no | +98.8¢ | +53.4¢ | 6 | 50 | 0 | >999% |
| KXCBDECISIONNZ-26OCT27-H25P /  | unsure | +98.0¢ | +68.9¢ | 369 | 50 | 0 | >999% |
| KXBUNDESLIGASCORE-26OCT30SVEM05-SVE5M051 /  | unsure | +98.0¢ | +84.6¢ | 3 | 50 | 0 | >999% |
| KXEFLCHAMPIONSHIPGAME-26NOV07BRCNOR-BRC /  | unsure | +97.7¢ | +2.2¢ | 14 | 50 | 0 | >999% |
| KXAFCCLGAME-26NOV02WASQUW-WAS /  | unsure | +96.8¢ | +82.0¢ | 5 | 50 | 0 | >999% |
| Al Ahli Saudi vs Al-Faisaly Al Ahli Saudi / Will Al Faisaly Saudi Club win on 2026-12-04? | no | +95.0¢ | +95.0¢ | 1 | 50 | 0 | >999% |
| KXSAUDIPLGAME-26OCT19FAYAAS-FAY /  | unsure | +93.7¢ | +57.2¢ | 24 | 50 | 0 | >999% |
| KXDFBPOKALSCORE-26OCT27BOCM05-BOC5M051 /  | unsure | +91.7¢ | +21.1¢ | 3 | 1 | 0 | >999% |
| KXAFCCLSCORE-26NOV03NUJSHP-NUJ0SHP1 /  | unsure | +87.4¢ | +42.8¢ | 8 | 50 | 0 | >999% |
| KXAFCCLGAME-26NOV02ITJAIN-ITJ /  | unsure | +81.2¢ | +6.7¢ | 18 | 50 | 0 | >999% |

- Fast-check sessions (every 15 sec): 43 run, 618 positive spreads seen; typical one lasted 690 sec, longest 120.0 min
- Same-site bundles in the last 3 days: 55. These only work if the listed outcomes cover every possibility, which still needs checking. Top ones:
  - polymarket: Grammys 2027: Best Latin Song Winner Hasta Jesus Tuvo Un Mal Dia - CA7 — 3 outcomes, +3.9¢ per $1
  - polymarket: Swiss Federal Council By-Election Winner Thomas Aeschi — 4 outcomes, +3.8¢ per $1
  - polymarket: Ebonyi, Nigeria Governor Election Winner Splendor Oko Eze — 3 outcomes, +3.8¢ per $1
  - polymarket: Next Senator in Klobuchar's Minnesota seat? Will Stancil — 6 outcomes, +3.8¢ per $1
  - polymarket: World Happiness Report 2027: last country Afghanistan — 6 outcomes, +3.7¢ per $1

## Forecast test

- Forecasts made: 135, settled: 110, still open: 27
- Accuracy score (lower is better): Claude 0.165, market 0.118 → so far the market is more accurate; gap +0.047 (± 0.015). Needs ~100 settled before this means much.
- Paper bets (when Claude disagreed by 5+ points): 77 bets, $25.14 staked, result $-2.98 (-12%)

---
How it works: `src/` has the code, `arb/` and `forecast/` hold the data. See `CHECKIN.md` for what the twice-weekly Claude check-in does.
