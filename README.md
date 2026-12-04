# Value at Risk for an Indian Equity & ETF Portfolio

Historical, parametric and Monte Carlo **Value at Risk (VaR)**, plus **Expected Shortfall (ES)** and a **Kupiec backtest**, for a hypothetical ₹10 lakh portfolio of NSE stocks and ETFs. All three methods use the same data, horizon and confidence levels so the results can be compared directly.

## Portfolio

| Asset | Weight | Asset | Weight |
|---|---|---|---|
| RELIANCE.NS (Energy) | 15% | ITC.NS (FMCG) | 10% |
| HDFCBANK.NS (Banking) | 15% | SUNPHARMA.NS (Pharma) | 10% |
| TCS.NS (IT) | 15% | NIFTYBEES.NS (Nifty 50 ETF) | 20% |
| GOLDBEES.NS (Gold ETF) | 15% | | |

- **Value:** ₹10,00,000 (hypothetical)
- **Data:** 1,234 daily adjusted closes, 6 Dec 2021 to 4 Dec 2026 (Yahoo Finance, saved in `outputs/prices.csv`)
- **Horizon:** 10 trading days (Basel convention). **Confidence levels:** 90%, 95%, 99%
- **Portfolio volatility:** 11.70% annualised

## Key results

10-day VaR and Expected Shortfall on ₹10,00,000:

| | 90% | 95% | 99% |
|---|---|---|---|
| Parametric VaR | ₹25,600 | ₹33,814 | ₹49,036 |
| Parametric VaR (zero-mean) | ₹29,421 | ₹37,603 | ₹52,765 |
| Historical VaR | ₹25,657 | ₹35,661 | ₹49,680 |
| Monte Carlo VaR | ₹25,451 | ₹33,688 | ₹48,732 |
| Parametric ES | ₹36,291 | ₹43,176 | ₹56,516 |
| Historical ES | ₹37,472 | ₹44,722 | ₹57,905 |
| Monte Carlo ES | ₹36,037 | ₹42,927 | ₹56,217 |

![VaR comparison](outputs/var_comparison.png)

1-day VaR backtest (rolling 250-day window, 983 test days, no look-ahead):

| Method | Exceptions | Expected | Kupiec p-value | Result (5%) |
|---|---|---|---|---|
| Historical @ 95% | 60 | 49.2 | 0.124 | Not rejected |
| Parametric @ 95% | 56 | 49.2 | 0.326 | Not rejected |
| Monte Carlo @ 95% | 56 | 49.2 | 0.326 | Not rejected |
| Historical @ 99% | 12 | 9.8 | 0.501 | Not rejected |
| Parametric @ 99% | 18 | 9.8 | 0.019 | **Rejected** |
| Monte Carlo @ 99% | 16 | 9.8 | 0.070 | Not rejected (borderline) |

### What the results show

- The three methods agree at the headline level: 10-day 99% VaR is about ₹49,000 (roughly 4.9% of the portfolio).
- Historical VaR is higher at 95%, which is consistent with real returns having fatter tails than a normal distribution.
- ES is always above VaR. At 99% it is about ₹7,500 to ₹8,200 higher.
- At 99%, parametric VaR is rejected by the Kupiec test. Parametric and Monte Carlo both assume normal returns, so they track each other and underestimate extreme losses. Historical VaR adapts to the actual tail and passes.
- Ignoring the expected return (zero-mean) raises 99% VaR by about ₹3,700.

## Methods

| Method | How it works | Main assumption |
|---|---|---|
| **Parametric** | `VaR = -V × (exp(μh + z·σ√h) − 1)` using the portfolio's mean and standard deviation | Returns are normal; volatility scales with √time |
| **Historical** | Percentile of actual past 10-day portfolio returns (overlapping windows) | The past distribution repeats |
| **Monte Carlo** | 100,000 correlated 10-day scenarios from a multivariate normal (sample mean and covariance of all 7 assets), then apply weights | Returns are multivariate normal |
| **Expected Shortfall** | Average loss on the days when the loss is beyond VaR, estimated with each of the three methods above | Same as the method used |

Charts for each method are in `outputs/` (`parametric_var.png`, `historical_var.png`, `monte_carlo_var.png`).

## Design choices

- **Log returns** add across days, which makes multi-day horizons simple. `expm1` converts back to simple returns for the rupee P&L.
- **Fixed weights**, rebalanced daily (assumption).
- **No look-ahead in the backtest:** each day's VaR uses only the previous 250 days (`shift(1)`), and Monte Carlo is re-estimated and re-simulated every day.
- **Kupiec proportion-of-failures test** checks whether the exception rate matches 1 − confidence (chi-square, 1 degree of freedom; above 3.84 rejects at 5%).
- **Reproducibility:** fixed random seed, and the notebook reuses `outputs/prices.csv` by default (`USE_SAVED_PRICES = True`).
- **Sanity checks:** portfolio volatility computed two ways (`√(wᵀΣw)` vs direct), ES > VaR, and VaR rising with confidence.

## Limitations

- **Overlapping windows:** about 1,200 historical 10-day windows but only about 120 independent ones, so the 99% historical estimate is uncertain.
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

**Google Colab:** click the badge at the top and run all cells. With `USE_SAVED_PRICES = True` the notebook uses the saved prices, so you get the same numbers as above. Set it to `False` to download fresh data (results will change slightly).

To use your own portfolio, edit the `PORTFOLIO` dictionary in the Inputs cell (NSE tickers end with `.NS`, weights must sum to 1).

## Tech stack

Python, NumPy, pandas, SciPy, Matplotlib, yfinance

## Author

**Abhishek Upadhyay**, B.Com, FRM Part 1 candidate. [LinkedIn](https://www.linkedin.com/in/abhishek-upadhyay-221660277)
