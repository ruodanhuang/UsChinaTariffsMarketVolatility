# U.S.–China tariffs and ETF volatility
**Ruodan Huang · University of Wisconsin–Madison**  
[Analysis notebook](analysis.ipynb) · [All nine comparisons](outputs/comparisons.csv) · [Rolling series](outputs/rolling_volatility.csv)

While interviewing the president of an international logistics company for a group project on the trade war, I heard how trade decisions play out in individual businesses. I wanted to look at a different scale: around the May 14, 2024 U.S. tariff announcement, did semiconductor stocks become more volatile, and how did their behavior compare with consumer staples and the broader market?

## What changed?

Semiconductors had the highest daily volatility in the sample, but that did not mean volatility rose around the announcement. In the main 20-day comparison, SOXX volatility **fell by 23.15%**, close to the 25.76% decline in SPY. XLP moved in the opposite direction. Neither test found a statistically significant change for any ETF at the 5% level in this window.

![Daily volatility before and after the announcement](outputs/event.png)

| ETF | Before | After | Relative change | F-test p | Brown–Forsythe p |
|---|---:|---:|---:|---:|---:|
| SOXX · Semiconductors | 2.0361% | 1.5647% | −23.15% | 0.2599 | 0.3776 |
| XLP · Consumer staples | 0.5231% | 0.7002% | +33.85% | 0.2129 | 0.5087 |
| SPY · S&P 500 | 0.7444% | 0.5526% | −25.76% | 0.2032 | 0.1786 |

The distinction between a relative change and a percentage-point change matters here. XLP rose by about **0.18 percentage points**. Its relatively low starting value makes that a 33.85% increase.

## Does the window matter?

![Relative volatility changes by window](outputs/windows.png)

The direction was consistent across all three windows, but the size was not. The decline in SOXX ranged from 31.35% over 10 days per side to 15.89% over 30. These windows share observations, so they are not independent replications.

Only SPY in the 30-day comparison had a Brown–Forsythe p-value below 0.05 (0.0143). Treating the nine Brown–Forsythe comparisons as one family gives a Bonferroni cutoff of 0.05/9 ≈ 0.0056. None clears that threshold (smallest adjusted p = 0.1287). This adjustment is an additional check on the original results.

## Looking beyond the event window

![Rolling daily volatility over 20 trading days](outputs/rolling.png)

The late-summer spike in SOXX volatility occurred well outside the main comparison. Each point uses the most recent 20 returns, so the first 19 points from May 14 still include pre-announcement returns.

## Data and method

- **Event:** [May 14 USTR announcement on Section 301 tariffs](https://ustr.gov/about-us/policy-offices/press-office/press-releases/2024/may/us-trade-representative-katherine-tai-take-further-action-china-tariffs-after-releasing-statutory). The reference date is the announcement, not implementation.
- **Sample:** Yahoo Finance via yfinance. The original run had 168 closing prices per ETF (January 2–August 30, 2024) and 167 daily log returns. The notebook requests adjusted prices explicitly.
- **Measure:** Daily volatility is the sample standard deviation of log returns, expressed as a percentage, not annualized. Relative change = 100 × (after / before − 1).
- **Timing:** April 16–May 13 versus May 14–June 11, with 20 trading days per side. The announcement day starts the second window. The notebook also plots trailing 20-day volatility to show changes outside these windows.
- **Inference:** Each ETF is compared with itself. The two-sided F-test compares variances under normality; the median-centered Brown–Forsythe test is less sensitive to non-normal returns.

![Full sample daily volatility](outputs/full.png)

## What the evidence cannot tell us

The short windows limit statistical power, and daily returns may not be independent. Other news could have affected prices. SPY provides context, not a causal control. These tests neither isolate the effect of tariffs nor directly test whether two ETFs responded differently. A useful next step would be to compare several announcements with matched non-event dates.

## Reproduce

Open [analysis.ipynb](analysis.ipynb) in Google Colab and run all cells with internet access. The notebook fetches prices, prints the sample dates, and generates four figures and CSV tables in `outputs/`. The final cell bundles them as `results.zip`.

The saved outputs come from the included Colab run with yfinance 0.2.66. Relative changes use unrounded values. Data revisions may slightly change the final digits on a later run.
