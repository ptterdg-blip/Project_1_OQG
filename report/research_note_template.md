# TLT vs. SHY

Peter · Oregon Quant Group · 12/01/2026

## Summary

This note compares TLT (20+ year Treasuries) and SHY (1–3 year Treasuries) from 2016 to 2025 to ask how two funds holding the same issuer's debt differ in risk, return and drivers, and whether either can be traded with a simple systematic rule. TLT carried almost ten times SHY's volatility and a 48% drawdown yet lost money, while SHY grew steadily. Once we take the risk-free rate (T-Bills) into account, neither funds perform better than cash, and the stock market explains almost none of either fund's moves. A 200-day moving-average rule did nothing for TLT and caught a real trend in SHY, but that edge rests largely on the 2022 rate hikes and is worth only about 0.14% a year over T-bills before trading costs.

## 1. Returns and Risk

![Cumulative returns of TLT and SHY, log scale](../figures/week1_cumulative_returns.png)

| | Annualized return | Annualized volatility | Max drawdown |
|---|---|---|---|
| TLT | −0.62% | 14.99% | −48.35% |
| SHY | 1.70% | 1.56% | −5.71% |

TLT is clearly riskier, with annualized volatility of 14.99% vs. 1.56% for SHY, daily moves as large as 5 to 7% vs. about 1%, and a maximum drawdown of 48.35% vs. 5.71%. Most of that is duration risk: with a duration of roughly 17 years, TLT swings hard on any move in long-term yields, whether the cause is inflation (the 2022 hiking cycle), fiscal and supply fears (the day after the 2016 election and the March 2020 stimulus), or a liquidity crunch like March 2020, when 8 of its 10 most extreme days occurred. SHY mainly carries near-term Fed policy risk and some reinvestment risk; its worst days followed hot CPI prints and hawkish Fed signals in 2022, and its best came when the March 2023 SVB collapse led markets to price out hikes, but a 2-year duration keeps those moves small. TLT’s extra risk went unrewarded, returning -0.62% a year and ending below its starting $1, while SHY returned 1.70% a year and grew to about $1.18. Per unit of volatility, SHY earned 1.09 to TLT’s -0.04, so short-term Treasuries won this decade on both raw and risk-adjusted returns.

## 2. Data Quality

![SHY: raw close, split-adjusted close and dividend-adjusted close](../figures/week2_shy_price_versions.png)

| Defect | Asset | What I found | How my code handled it |
|---|---|---|---|
| Missing days | TLT & SHY | 94 weekdays with no data, all NYSE closures (holidays, national days of mourning) | No fix needed: these days never traded. Filling them would create fake 0% returns and understate volatility |
| Zero-volume days | TLT & SHY | 0 days | No fix needed. A `Volume > 0` guard filter would remove them |
| Impossible prices | TLT & SHY | 0 days | No fix needed. A guard filter would drop bad rows |
| Ticker changes | TLT & SHY | None | No fix needed. Old and new histories would be joined into one series |

Median daily dollar volume: TLT $1.77 billion, SHY $231 million (TLT is 7.7× more liquid).

The verdict is that both TLT and SHY passed every defect check, so my code did not need to fix anything. Each asset has 2,514 trading days from January 4, 2016 to December 31, 2025, with no missing values, no zero-volume days, no impossible prices, and no ticker changes. The 94 weekdays absent from each file are not missing data; everyone is an NYSE closure, including standard holidays, Good Fridays, and the national days of mourning on December 5, 2018 and January 9, 2025. Both assets share identical dates, and filling those days would only create fake 0% returns and likely understate volatility. If defects had appeared, I'd use `dropna()` for missing values, `Volume > 0` guard filter for zero-volume days, a `~impossible` mask to drop bad price rows, and join old and new histories for any ticker changes.

## 3. Volatility

![21-day rolling annualized volatility for TLT and SHY](../figures/week3_rolling_volatility.png)

| Asset | Spike date | 21-day vol | Event |
|---|---|---|---|
| TLT | 2020-03-27 | 61.36% | COVID crash and liquidity crunch |
| TLT | 2023-11-09 | 25.70% | Late-2023 long-bond selloff |
| TLT | 2022-12-09 | 25.60% | 2022 Fed hiking cycle |
| SHY | 2023-03-29 | 6.07% | Silicon Valley Bank collapse |
| SHY | 2020-03-27 | 3.56% | COVID crash |
| SHY | 2022-07-06 | 3.54% | 2022 Fed hiking cycle |

Market panic hits both assets, but depends on what causes the panic. A market-wide shock hits both at once, for example, In March 2020, COVID pushed TLT's 21 day-volatility to 61.4% (4.4x its normal level) and SHY's to 3.56% (2.7x normal) in the same week. Shocks to one part of the yield curve mostly stays isolated. SHY follows expectations for the next few Fed moves, so its worst stretch came with the March 2023 SVB collapse (6.07%, 4.6x normal), while TLT rose only to 1.6x its normal level. TLT follows long-term inflation and Treasury supply, so the late-2023 long-bond selloff hit TLT harder. The two still share a common rate environment: their rolling volatilities have a correlation of 0.59, and both roughly doubled during the 2022-23 hiking cycle. Since volatility clusters for both assets, a crisis that reaches both tends to last for weeks. SHY offers the least protection when the panic is broad.

## 4. What Drives Them

![252-day rolling beta to SPY for TLT and SHY](../figures/week4_rolling_beta.png)

| | TLT | SHY | SPY |
|---|---|---|---|
| Sharpe | −0.11 | −0.30 | 0.74 |
| Sortino | −0.16 | −0.43 | 1.04 |
| Beta | −0.14 | −0.01 | 1.00 |
| Alpha (annual) | +0.22% | −0.38% | 0.00% |
| Alpha t-stat | 0.05 | −0.76 | — |
| R² | 0.03 | 0.01 | 1.00 |

Once risk is taken into account, neither bond fund was a good deal from 2016 to 2025. The Sharpe Ratio measures how much an investment earns above a risk free rate (3-month T-bills, which paid about 2.2% a year) for each unit of bumpiness, and both scored below zero (TLT: -0.11, SHY: -0.30, against SPY: 0.74). This means that both lost to cash. The rankings flipped from our week 1 results, where SHY had the better raw returns, but that does not make TLT better. When both lose to cash, dividing the shortfall by TLT's much large swings simply makes it score look less negative, while SHY which is almost cash itself, has its tiny 0.5% shortfall magnified by its tiny swings. The stock market explains almost none of either fund's movement. Beta, which measures how much an asset moves when stocks move 1%, is -0.14 for TLT, and about zero for SHY. Bonds are driven by interest rates, not stocks and the R^2 shows stocks explain only about 3% and 0.6% of their daily moves. Furthermore, there is no real alpha: TLT is +0.22% a year, and SHY's is -0.38%, both far below the threshold of 2 needed to rule out luck. Finally, TLT's link to stocks was not stable. It's rolling one-year beta stayed betwen about -0.15 and -0.50 through 2021, so it rose when stocks fell and cushioned a portfolio, including during the COVID crash in 2020. In the 2022 inlation shock, rising rates hurt stocks and bonds together, and TLT's beta turned positive in November, peaking near +0.48 in mid-2024, so the cushion disappeared whne it was needed. SHY stayed near zero the entire decade.

## 5. A Systematic Rule

The rule: hold the asset when its price is above its 200-day moving average, otherwise hold T-bills. Signals are lagged one day to avoid look-ahead bias, and Sharpe is measured on returns above the T-bill. The sample starts in October 2016, after the first 200 days are used to build the average.

![Growth of $1: 200-day rule vs. buy and hold](../figures/week5_equity_curves.png)

| | TLT rule | TLT buy & hold | SHY rule | SHY buy & hold |
|---|---|---|---|---|
| Sharpe | −0.23 | −0.19 | 0.11 | −0.37 |
| Max drawdown | −37% | −48% | −2% | −6% |
| Total return | −6% | −15% | 25% | 17% |
| Trades | 107 | 1 | 47 | 1 |
| Cost where edge vanishes | no edge before costs | — | ≈13 bp | — |
| Shuffled runs beaten | 36% | — | 99% | — |

![Real Sharpe vs. 500 shuffled histories](../figures/week5_shuffle_test.png)

![Sharpe by moving-average window](../figures/week5_window_sensitivity.png)

The 200-day rule survived on SHY, but only narrowly, and it did not survive on TLT. Before costs (cash earning the T-bill, Sharpe measured on excess returns), the rule reduced the max drawdown on both assets (TLT −37% vs. −48%, SHY −2% vs. −6%), but it only won on Sharpe for SHY (0.11 vs. −0.37). On TLT it lost (−0.23 vs. −0.19), so TLT had no edge even before costs. SHY's edge vanished at about 13 bp per trade. That is well above SHY's realistic cost of 1–2 bp, but SHY's tiny volatility makes every basis point expensive: just 5 bp drops its Sharpe from 0.11 to −0.09. In the shuffle test, TLT's real Sharpe beat only 36% of shuffled runs, so there is no evidence the rule did anything there, while SHY's beat 99%, which is evidence of a real trend. Across windows from 50 to 400 days, SHY's rule beat buy and hold every time (Sharpe −0.08 to 0.13), so 200 isn't a magic number, although the line is jagged rather than a smooth hill. TLT stayed between −0.24 and −0.11 at every window, close to buy and hold. Still, the SHY result is fragile. Much of the edge comes from sitting in T-bills during the 2022 rate hikes (excluding 2022, the gap shrinks to 0.11 vs. 0.05), and building the signal from the raw Close instead of Adj Close cuts the rule's Sharpe from 0.11 to 0.01. Overall, the rule captured a real trend in SHY in this sample, but the evidence rests largely on a single rate cycle.

## 6. Verdict

**How the assets differ:** Both funds hold U.S. Treasuries, but they react to different parts of the yield curve. TLT, with a duration of about 17 years, moves with long-term inflation expectations and Treasury supply. It carried almost ten times SHY's volatility and a 48% drawdown, and none of that risk was rewarded. SHY, with a duration of about 2 years, follows the next few Fed moves and behaves almost like cash. Neither beat T-bills after adjusting for risk, and neither is driven by the stock market. TLT's value as a stock hedge disappeared in 2022, when rising rates hit stocks and bonds together. Broad panics like March 2020 hit both funds at once, but shocks to one end of the curve, like SVB for SHY or the late-2023 long-bond selloff for TLT, mostly stay isolated. TLT is also far more liquid, trading about 7.7 times SHY's dollar volume.

**What evidence would change my mind about their tradability:** All of these results are in-sample (2016–2025). The 200-day rule's edge on SHY comes mostly from one rate-hiking cycle and is worth only about 0.14% a year over T-bills before costs. At 5 bp per trade it falls behind T-bills. I would believe SHY is tradable with this rule if it beat T-bills after realistic costs on data it has never seen: SHY's earlier history (2002–2015, which includes the 2004–06 hikes, the 2008 cuts and the 2013 taper scare), similar short-term Treasury funds such as VGSH or SCHO, and live paper trading from 2026 onward. For TLT, I would need to see the rule beat buy and hold in a different rate regime, or TLT's negative beta to stocks return, which would make it worth holding as a hedge even without a trading edge.
