# SPY Moving Average Crossover Backtesting

## Overview

This academic project compares two simple moving-average (SMA) crossover strategies—20/50-day and 50/200-day—against a Buy & Hold benchmark using historical prices for SPY, an exchange-traded fund tracking the S&P 500. The analysis began with a roughly five-year dataset and was extended to roughly fifteen years to examine performance across a wider range of market environments.

The goal is to compare portfolio growth and risk metrics, **not** to predict future returns or provide investment advice.

## Strategies and approach

- **20/50 SMA:** Compare the 20-day average with the 50-day average to generate a position signal.
- **50/200 SMA:** Compare the 50-day average with the 200-day average to generate a position signal.
- **Buy & Hold:** Invest in SPY as a reference strategy.
- Backtests use historical signals and lagged positions to reduce look-ahead bias.
- The notebooks evaluate portfolio returns, annualized volatility, Sharpe ratio, maximum drawdown, and transactions. They model a **0.05% cost per transaction**.
- A $10,000 starting portfolio is used in the extended analysis.

## Saved results: extended backtest

| Strategy | Total return | Sharpe ratio | Maximum drawdown | Trades |
| --- | ---: | ---: | ---: | ---: |
| Buy & Hold | 522.13% | 0.88 | -32.05% | 1 |
| 20/50 SMA | 174.78% | 0.69 | -28.47% | 72 |
| 50/200 SMA | 262.78% | 0.73 | -32.05% | 13 |

The reported performance figures are based on the saved backtesting results. The 15-year notebook was also executed in Google Colab using the supplied historical dataset, reproducing the reported cumulative returns and Sharpe ratios. Results depend on the selected evaluation period, price adjustments, transaction costs, and execution assumptions.

![15-year portfolio growth](SPY_15_Year_Portfolio_Growth.png)

## Files

- `01_five_year_backtest.ipynb` — initial approximately five-year analysis.
- `02_fifteen_year_backtest.ipynb` — extended analysis, performance comparisons, transaction costs, and validations.
- `SPY_5_Year_Fixed_Data.csv` and `SPY_15_Year_Data.csv` — saved market-data inputs used by the notebooks.
- `SPY_Performance_Summary.csv` and `SPY_15_Year_Performance_Summary.csv` — saved performance summaries.
- `*.png` — saved charts for strategy signals, growth, drawdown, and validation.
- `requirements.txt` — Python packages used by the notebooks.

**File layout:** The notebooks, input CSVs, results, and figures are kept in the repository root to preserve the original notebook file paths. When running locally, open Jupyter from this repository's root folder.

## How to run

1. Download or clone the repository and open a terminal in the repository folder.
2. Install Python 3 and the packages with `python -m pip install -r requirements.txt`.
3. Launch Jupyter with `jupyter lab` (or open the notebooks in an equivalent Python/Jupyter environment).
4. Run `01_five_year_backtest.ipynb` or `02_fifteen_year_backtest.ipynb` from top to bottom.
5. Compare your resulting performance tables against the saved performance-summary CSV files.

The notebooks prefer the saved input CSVs when present and may otherwise request data from Yahoo Finance using `yfinance`. Internet availability, changes to the data provider, or package-version differences could change results. Rerunning can create additional CSV and PNG files in the repository root, as the original notebooks write their output files there.

## Limitations

This is a historical, educational backtest. Moving-average rules can underperform Buy & Hold; trading costs, execution assumptions, signal timing, and dataset selection matter. These results do not establish future profitability. The notebooks have been preserved largely as originally written; a clean-environment run and methodological audit are still recommended before treating the repository as a fully reproducible research artifact.
