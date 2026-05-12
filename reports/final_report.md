# Predicting Price Moves with News Sentiment

## Executive Summary

This project evaluates whether financial news sentiment can help explain daily stock price movement. We combined a large headline dataset with historical market data for selected tickers, built a sentiment scoring pipeline, computed technical indicators, and measured statistical association between sentiment and returns. Results indicate weak linear correlation in the baseline setup, suggesting sentiment alone is not a strong standalone predictor, but may still be useful when combined with timing features, lag structures, and technical context.

## Business Context

Nova Financial Solutions aims to improve forecasting quality by linking market narrative to observed price action. Since headline volume is high and signal quality is mixed, the core objective is to separate informative narrative effects from noise and convert findings into practical strategy guidance.

## Data and Methodology

### Datasets
- Financial news dataset (`headline`, `publisher`, `date`, `stock`, `url`)
- Historical daily stock prices (`Date`, `Open`, `High`, `Low`, `Close`, `Adj Close`/`Close`, `Volume`)

### Workflow
1. Exploratory Data Analysis (Task 1)
2. Technical indicator analysis (Task 2)
3. Sentiment-return correlation analysis (Task 3)

## Task 1 - Exploratory Data Analysis

### What was analyzed
- Headline text length distribution
- Publisher activity concentration
- Publication frequency over dates and hours
- Recurring topics via TF-IDF keywords and phrases

### Key insights
- News flow is uneven over time with identifiable publication spikes.
- A small subset of publishers contributes a large proportion of headlines.
- Recurrent headline themes include analyst ratings, target changes, earnings events, and momentum language.
- Publication timing has strong structure, useful for downstream event-window analysis.

## Task 2 - Technical Indicator Analysis

### Indicators computed
- SMA (10, 20)
- EMA (12, 26)
- RSI (14)
- MACD + signal + histogram

### Findings
- Moving averages highlight medium-term trend transitions and crossover periods.
- RSI captures overbought/oversold regimes but should be interpreted with trend context.
- MACD signals momentum shifts that can help frame whether sentiment shocks occur in aligned or opposing trend environments.

## Task 3 - Sentiment and Return Correlation

### Steps
- Scored headlines with VADER compound sentiment.
- Normalized timestamps and aligned each headline to the next trading day for its ticker.
- Aggregated multiple same-day headlines per stock to average daily sentiment.
- Computed daily returns from adjusted close (or close fallback when adjusted close unavailable).
- Measured Pearson correlation and visualized relationship with scatter and category bar charts.

### Result summary
- Baseline Pearson correlation was weak (near zero in the executed run).
- Average return differences by sentiment class were limited in the baseline aggregation.

## Interpretation

The weak correlation suggests the baseline sentiment signal is insufficient by itself for robust directional prediction at daily granularity. This is expected in noisy markets where macro releases, liquidity regimes, and company-specific catalysts simultaneously influence returns. Sentiment likely contributes incremental signal when engineered with richer context (lag windows, event types, surprise terms, volatility state).

## Investment Strategy Recommendations

1. Use sentiment as a **feature**, not a standalone trigger.
2. Combine headline sentiment with trend and momentum filters (e.g., MA slope + MACD regime).
3. Apply lag-aware models (same day, +1 day, +2 day windows) instead of only contemporaneous correlation.
4. Weight headlines by source reliability and novelty.
5. Prioritize event-specific subsets (earnings, guidance, analyst action) over broad mixed headline pools.

## Limitations

- Correlation does not imply causation.
- Daily aggregation may blur intraday reaction timing.
- VADER may miss finance-specific nuance and sarcasm.
- Market-wide factors and sector dynamics are uncontrolled in baseline analysis.

## Next Steps

- Add lagged and rolling-window correlations by ticker.
- Train predictive models using sentiment + technical + volume features.
- Evaluate out-of-sample forecasting performance and stability.
- Compare alternative sentiment tools (TextBlob, domain-adapted lexicons, transformer models).

## Conclusion

The project established a reproducible pipeline from raw financial text and prices to measurable sentiment-return analytics. While baseline linear correlation is weak, the analysis identifies practical pathways to improve predictive value by integrating sentiment with market structure features and better temporal design.
