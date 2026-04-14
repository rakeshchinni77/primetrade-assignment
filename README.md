# Primetrade Assignment: Trader Performance vs Market Sentiment

## Objective

Analyze how market sentiment (Fear/Greed) relates to trader behavior and performance on Hyperliquid, and derive actionable strategy rules.

## Project Structure

```text
primetrade-assignment/
├── data/
│   ├── sentiment.csv
│   └── trader_data.csv
├── notebooks/
│   └── analysis.ipynb
├── outputs/
│   ├── pnl_vs_sentiment.png
│   ├── winrate.png
│   ├── trade_frequency.png
│   ├── leverage.png
│   ├── long_short_behavior.png
│   ├── segment_leverage_pnl.png
│   └── segment_frequency_pnl.png
├── README.md
└── requirements.txt
```

## Setup

1. Open terminal at project root.
2. Create and activate a virtual environment.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

## How to Run

1. Open `notebooks/analysis.ipynb`.
2. Select a Python kernel with installed dependencies.
3. Run all cells from top to bottom.
4. Confirm charts are generated in `outputs/`.

## Outputs Generated

- `outputs/pnl_vs_sentiment.png`
- `outputs/winrate.png`
- `outputs/trade_frequency.png`
- `outputs/leverage.png`
- `outputs/long_short_behavior.png`
- `outputs/segment_leverage_pnl.png`
- `outputs/segment_frequency_pnl.png`

## One-Page Summary

### Methodology

- Loaded and audited both datasets (shape, missing values, duplicates, type checks, parse validation).
- Parsed timestamps to daily keys and validated date overlap.
- Merged trader records with daily sentiment without row loss.
- Standardized sentiment into `Fear`, `Greed`, and `Neutral`.
- Built a tidy trader-day table with five core metrics:
  - `daily_pnl`
  - `win_rate`
  - `trades_per_day`
  - `avg_trade_size_usd`
  - `avg_leverage_proxy`
- Produced focused visual analysis and light segmentation:
  - High vs Low leverage
  - Frequent vs Infrequent traders

### Three Key Insights

1. PnL profile differs across sentiment regimes: Fear has higher mean PnL, while Greed has higher median PnL, indicating tail effects vs central tendency differences.
2. Win rates are relatively stable across regimes, suggesting profitability differences are driven more by behavior (leverage, size, frequency) than directional accuracy.
3. Segmentation shows behavior dominates outcomes:
   - Low-leverage traders outperform high-leverage traders across regimes.
   - Frequent traders outperform infrequent traders, with a wider gap during Fear periods.

### Two Actionable Strategy Rules

1. Fear + High-leverage traders:
   - Reduce leverage below segment median and avoid increasing frequency.
   - Benefit: lower drawdown risk and better capital protection during volatile uncertainty.
2. Greed + Frequent traders:
   - Maintain participation but cap leverage and prioritize trades with positive recent win-rate signals.
   - Benefit: capture momentum opportunities while controlling overconfidence-driven overexposure.

## Reproducibility Notes

- Notebook is designed to run end-to-end in sequence.
- All intermediate tables and final charts are generated from source CSV files in `data/`.
