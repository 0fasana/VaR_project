# Value at Risk for an Indian Equity & ETF Portfolio

Historical, parametric and Monte Carlo **Value at Risk (VaR)**, plus **Expected Shortfall (ES)** and a **Kupiec backtest**, for a hypothetical ₹10 lakh portfolio of NSE stocks and ETFs. All three methods use the same data, horizon and confidence levels so they can be compared directly.

## Background

**Value at Risk (VaR)** answers: *"What is the most I can expect to lose over a given period, at a given confidence level?"* A 10-day 99% VaR of ₹X means that, on 99% of 10-day periods, the loss should not exceed ₹X. It says nothing about how bad the remaining 1% can be.

**Expected Shortfall (ES)** fills that gap. It is the average loss on the days when the loss is worse than VaR. It is one measure, and like VaR it can be estimated in different ways. ES is always larger than VaR at the same confidence level. Under Basel's FRTB rules, ES (at 97.5%) replaced 99% VaR for market-risk capital.

**Backtesting** checks whether a VaR model works. If a 99% VaR is right, losses should exceed it on about 1% of days. Each such day is an *exception*. The **Kupiec test** checks whether the observed number of exceptions is statistically consistent with the expected number.

## Portfolio

| Asset | Weight | Asset | Weight |
|---|---|---|---|
| RELIANCE.NS (Energy) | 15% | ITC.NS (FMCG) | 10% |
| HDFCBANK.NS (Banking) | 15% | SUNPHARMA.NS (Pharma) | 10% |
| TCS.NS (IT) | 15% | NIFTYBEES.NS (Nifty 50 ETF) | 20% |
| GOLDBEES.NS (Gold ETF) | 15% | | |

- **Value:** ₹10,00,000 (hypothetical)
- **Data:** 5 years of daily adjusted closing prices from Yahoo Finance, saved in `outputs/prices.csv`
- **Horizon:** 10 trading days (Basel convention)
- **Confidence levels:** 90%, 95%, 99%

## Methods

| Method | How it works | Main assumption |
|---|---|---|
| **Parametric** | `VaR = -V × (exp(μh + z·σ√h) − 1)` using the portfolio's mean and standard deviation | Returns are normal; volatility scales with √time |
| **Historical** | Percentile of actual past 10-day portfolio returns (overlapping windows) | The past distribution repeats |
| **Monte Carlo** | 100,000 correlated 10-day scenarios from a multivariate normal (sample mean and covariance of all 7 assets), then apply the weights | Returns are multivariate normal |
| **Expected Shortfall** | Average loss beyond VaR, estimated with each of the three methods above | Same as the method used |

A zero-mean parametric variant is also reported, because many risk teams ignore the expected return when measuring VaR.

## Results

The notebook produces these outputs on every run (saved in `outputs/`):

**VaR and ES by method and confidence level**

![Results table](outputs/results_table.png)

![VaR comparison](outputs/var_comparison.png)

**Distribution of 10-day P&L with VaR lines for each method**

![Parametric VaR](outputs/parametric_var.png)

![Historical VaR](outputs/historical_var.png)

![Monte Carlo VaR](outputs/monte_carlo_var.png)

**1-day VaR backtest with Kupiec test**

![Backtest table](outputs/backtest_table.png)

CSV versions of the tables are in `outputs/var_results.csv` and `outputs/backtest_results.csv`.

### How to read the results

- VaR should rise with the confidence level, and ES should be above VaR for every method.
- Parametric and Monte Carlo use the same normal assumption, so they should give similar numbers. Any gap between them is simulation noise.
- Historical VaR uses actual returns. Where it is higher than parametric VaR, real returns have fatter tails than a normal distribution.
- A method that underestimates risk shows up in the backtest as more exceptions than expected, and a small Kupiec p-value (below 0.05 rejects the model at the 5% level).
- Normal-based methods tend to struggle most at 99%, where the tail matters most.

## Design choices

- **Log returns** add across days, which makes multi-day horizons simple. `expm1` converts back to simple returns for the rupee P&L.
- **Fixed weights**, rebalanced daily (assumption).
- **No look-ahead in the backtest:** each day's VaR uses only the previous 250 days (`shift(1)`), and Monte Carlo is re-estimated and re-simulated every day.
- **Reproducibility:** fixed random seed, and the notebook reuses `outputs/prices.csv` by default (`USE_SAVED_PRICES = True`).
- **Sanity checks:** portfolio volatility computed two ways (`√(wᵀΣw)` vs direct), ES > VaR, and VaR rising with confidence.

## Limitations

- **Overlapping windows:** consecutive 10-day windows share 9 of 10 days, so there are only about one-tenth as many independent observations as rows. The 99% historical estimate is uncertain.
- **Normality** in the parametric and Monte Carlo methods understates fat tails.
- **Constant volatility** and fixed weights; real markets show volatility clustering.
- **Backtest power:** at 99% only about 10 exceptions are expected, so the test has limited power. Kupiec checks the exception count, not whether exceptions cluster (a Christoffersen test would).
- **Hypothetical portfolio.** Yahoo Finance data is not an official source. Not investment advice.

## Repository structure

```
VaR_project/
├── var_analysis.ipynb      # full analysis (run top to bottom)
├── outputs/                # prices.csv, results CSVs, charts, table images
├── requirements.txt
├── .gitignore
└── README.md
```

## How to run

**Locally**

```bash
git clone https://github.com/YOUR_USERNAME/VaR_project.git
cd VaR_project
pip install -r requirements.txt
jupyter notebook var_analysis.ipynb
```

**Google Colab:** click the badge at the top and run all cells. With `USE_SAVED_PRICES = True` the notebook uses the saved prices, so the results match the images in `outputs/`. Set it to `False` to download fresh data (results will change slightly).

To use your own portfolio, edit the `PORTFOLIO` dictionary in the Inputs cell (NSE tickers end with `.NS`, weights must sum to 1).

## Tech stack

Python, NumPy, pandas, SciPy, Matplotlib, yfinance

## Author

**Abhishek Upadhyay**, B.Com, FRM Part 1 candidate. [LinkedIn](https://www.linkedin.com/in/abhishek-upadhyay-221660277)
