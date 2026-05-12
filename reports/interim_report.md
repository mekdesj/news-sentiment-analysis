# Interim Report - News Sentiment Analysis

## Scope Completed

This interim submission includes:
- Task 1 completed (EDA notebook with insights and visualizations)
- Initial and extended Task 2 progress (technical indicators implemented and plotted)
- Project scaffold with CI workflow and reproducible structure

## Data Loading and Cleaning Summary

- Loaded financial news records from `data/raw/newsData/raw_analyst_ratings.csv`.
- Parsed article timestamps to timezone-aware datetime values and handled invalid parses with coercion.
- Checked and summarized missing values, duplicates, and column consistency.
- Loaded stock price data from ticker CSV files in `data/raw/yfinance_data/Data`.
- Parsed `Date` field and cast OHLCV columns to numeric.
- Added a compatibility fallback to create `Adj Close` from `Close` when adjusted prices are absent in source files.

## Key EDA Findings

### 1) Publication Trends
- Daily article volume varies significantly over time with clear spike days.
- Spikes likely align with earnings periods, analyst rating updates, and major market events.

### 2) Publisher Activity
- News production is concentrated among a small number of highly active publishers.
- Publisher names containing email-like values were further decomposed to domain level for contribution patterns.

### 3) Headline and Topic Patterns
- Headline length distribution is moderately concentrated with a right tail of longer titles.
- TF-IDF keyword extraction surfaced recurring market language (rating changes, earnings, target price, momentum terms).

## Initial Stock Price Analysis (Technical Indicators)

Implemented and visualized:
- SMA (10, 20) and EMA (12, 26)
- RSI (14)
- MACD, signal line, and histogram

Observations:
- Moving averages provide trend context and crossover hints.
- RSI highlights potential overbought/oversold windows.
- MACD dynamics reveal momentum shifts around trend changes.

## Challenges Encountered

- GitHub push limits blocked large raw CSV tracking; resolved using Git LFS.
- Source price files did not include `Adj Close` for all tickers; resolved via controlled fallback to `Close`.
- Notebook execution dependencies were missing initially; resolved by installing notebook tooling and runtime libraries.

## Plan for Final Submission

- Finalize Task 2 interpretation and per-ticker comparative notes.
- Complete Task 3 sentiment-return analysis write-up with stronger narrative interpretation.
- Add clear investment strategy recommendations tied to observed evidence.
- Finalize Medium-style report with concise methodology, findings, limitations, and next steps.
