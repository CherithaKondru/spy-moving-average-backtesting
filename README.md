# SPY Moving Average Crossover Backtesting

Python/Jupyter academic project comparing two simple moving-average crossover strategies (20/50 and 50/200 trading days) with a Buy & Hold SPY benchmark, using a five-year exploratory study and an extended historical study. It evaluates cumulative return, volatility, Sharpe ratio, drawdown, transaction costs, trade logs, and validation checks.

## Research question

How do simple moving-average timing strategies compare with holding SPY, especially in cumulative returns and drawdown, across different historical market environments? This project analyzes historical performance; it does not forecast future returns.

## Project layout

```text
spy-moving-average-backtesting/
├── README.md
├── requirements.txt
├── .gitignore
├── 01_five_year_backtest.ipynb
├── 02_fifteen_year_backtest.ipynb
├── data/
│   ├── SPY_5_Year_Fixed_Data.csv
│   └── SPY_15_Year_Data.csv
├── results/           # CSV summaries, trade logs, checks, and daily results
└── figures/           # 13 PNG plots and charts
```

The two notebooks stay in the repository root to make it easy to run them with relative paths to `data/`, `results/`, and `figures/`. The saved datasets, tables, and charts come from the original analysis. The notebook code was adjusted only to point input/output file paths to these folders and to create the output folders when needed; backtesting rules and saved result cells were retained.

## Strategies and methodology

- **20/50 SMA:** Hold SPY when the 20-day closing-price SMA is above the 50-day SMA; otherwise hold cash.
- **50/200 SMA:** Hold SPY when the 50-day closing-price SMA is above the 200-day SMA; otherwise hold cash.
- **Buy & Hold:** Hold SPY throughout the evaluation period as the reference strategy.

Signals are based on close-price moving averages, and the study shifts positions to avoid using a signal on the same day it is calculated. The extended test uses adjusted open-to-open price returns, an initial portfolio value of **$10,000**, **0.05% per transaction**, zero interest on cash, and a **0% risk-free rate** for Sharpe calculations. Market slippage, taxes, and other real-world execution frictions are not fully modeled.

## Periods

| Analysis | Historical input | Extended strategy evaluation |
| --- | --- | --- |
| Five-year initial analysis | Approximately Nov 2021 to Nov 2026 | See five-year notebook |
| Extended analysis | Nov 28, 2011 to Nov 25, 2026 | Sep 12, 2012 to Nov 25, 2026 |

The extended analysis downloads approximately 15 years of SPY data but evaluates strategies for approximately **14.2 years**, after a warm-up for the 200-day moving average.

## Extended backtest results

| Strategy | Total return | Annualized return | Sharpe | Max drawdown | Trades | Ending portfolio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Buy & Hold | 522.13% | 13.74% | 0.88 | -32.05% | 1 | $62,213.29 |
| 20/50 SMA | 174.78% | 7.38% | 0.69 | -28.47% | 72 | $27,477.65 |
| 50/200 SMA | 262.78% | 9.50% | 0.73 | -32.05% | 13 | $36,277.69 |

Source: [`results/SPY_15_Year_Performance_Summary.csv`](results/SPY_15_Year_Performance_Summary.csv). The 20/50 strategy experienced lower maximum drawdown in this historical window, but both timing strategies lagged Buy & Hold on total return and Sharpe ratio. The initial entry for Buy & Hold is counted as a transaction.

### Growth and drawdowns

![15-year portfolio growth](figures/SPY_15_Year_Portfolio_Growth.png)

![15-year drawdowns](figures/SPY_15_Year_Drawdown_Comparison.png)

### Other visualizations

- [20/50 crossover](figures/SPY_15_Year_20_50_Crossover.png) and [50/200 crossover](figures/SPY_15_Year_50_200_Crossover.png)
- [Annual returns heatmap](figures/SPY_15_Year_Annual_Returns_Heatmap.png)
- [Transaction-cost comparison](figures/SPY_15_Year_Transaction_Cost_Comparison.png)
- [Market-decline comparison](figures/SPY_15_Year_Market_Decline_Comparison.png)
- [Dividend-adjustment validation](figures/SPY_15_Year_Dividend_Validation.png)

Additional original figures and result tables are in [`figures/`](figures/) and [`results/`](results/).

## How to run

1. Download the repository from **Code → Download ZIP**, then extract it. Alternatively, clone it with Git.
2. Open a terminal in the extracted **repository root**, the folder containing `README.md`.
3. Install the dependencies: `python -m pip install -r requirements.txt`.
4. Start JupyterLab with `jupyter lab`, then open `01_five_year_backtest.ipynb` or `02_fifteen_year_backtest.ipynb`.
5. Choose **Run All**. The notebooks look for their historical input CSVs in `data/` and save generated tables to `results/` and figures to `figures/`.
6. Compare performance summaries with the checked-in CSVs in `results/`.

**Google Colab:** Upload the notebook, then create a `data` folder in the Colab file panel and upload the corresponding historical CSV into that folder. Run all cells with the working directory set to `/content`; outputs will be saved in `/content/results` and `/content/figures`. Colab storage is temporary.

Saved historical input CSVs are preferred when present, rather than downloading possibly revised market data. The original versions of both notebooks were executed in Google Colab with the saved inputs, and the extended notebook reproduced its recorded headline total returns and Sharpe ratios. The reorganized path-only version should also be checked end-to-end before publishing.

## Scope and limitations

- These are historical, **in-sample** comparisons, not out-of-sample or live trading results.
- The strategies use closing-price SMA signals and adjusted opening-price return calculations; actual trade fills, spreads, slippage, and fees may differ.
- Cash interest is ignored, and the reported Sharpe ratio assumes a zero risk-free rate.
- Dividend adjustments and historical price-vendor changes can affect comparisons.
- The five-year and extended tests have different evaluation periods; results should not be compared as equal-length tests.
- Results for SPY do not automatically generalize to other assets.

*Educational project, not investment advice.*
