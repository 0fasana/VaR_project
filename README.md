# Portfolio Value at Risk (VaR) – Indian Equity & ETF Portfolio

**Historical, Parametric and Monte Carlo VaR | Expected Shortfall | Kupiec Backtesting**

A Python-based market risk analysis of a hypothetical ₹10 lakh portfolio consisting of Indian equities and ETFs. The project compares three VaR methodologies, estimates Expected Shortfall (ES), and evaluates model performance through statistical backtesting.

## Portfolio

| Asset | Sector / Exposure | Weight |
|---|---|---:|
| RELIANCE.NS | Energy | 15% |
| HDFCBANK.NS | Banking | 15% |
| TCS.NS | IT | 15% |
| ITC.NS | FMCG | 10% |
| SUNPHARMA.NS | Pharma | 10% |
| NIFTYBEES.NS | Nifty 50 ETF | 20% |
| GOLDBEES.NS | Gold ETF | 15% |
| **Total** | | **100%** |

- Portfolio value: ₹10,00,000 (hypothetical)
- Data: Five years of daily adjusted closing prices from Yahoo Finance.
- Holding period: 10 trading days.
- Confidence levels: 90%, 95% and 99%.
- Monte Carlo simulations: 100,000 scenarios.

## Methodology

**1. Parametric VaR (Variance-Covariance)**

Estimates potential losses using portfolio mean return and standard deviation, assuming normally distributed returns. A zero-mean variant is also included.

**2. Historical Simulation VaR**

Uses actual historical rolling 10-day portfolio returns to estimate potential losses without assuming a specific return distribution.

**3. Monte Carlo VaR**

Generates correlated asset return scenarios using a multivariate normal distribution based on historical mean returns and covariance. Portfolio weights are applied to calculate simulated P&L.

**4. Expected Shortfall (ES)**

Estimates the average portfolio loss beyond the VaR threshold, providing additional information about tail risk.

**5. Kupiec POF Backtesting**

Evaluates whether the observed frequency of VaR exceptions is statistically consistent with the expected exception rate. Uses a rolling 250-day estimation window and a 5% significance level.

*Note: The primary VaR analysis uses a 10-day horizon, while the backtesting exercise evaluates 1-day VaR.*

## Results

The notebook automatically generates and saves:

- VaR and Expected Shortfall comparison across methodologies and confidence levels.
- Parametric, Historical and Monte Carlo P&L distributions with VaR thresholds.
- Comparative VaR visualisation.
- Backtesting results, including observed exceptions, expected exceptions, Kupiec LR statistics and p-values.

Results are exported as CSV files and visualisations in the `outputs/` directory. Numerical estimates are generated dynamically and are intentionally not hardcoded in this README.

## Key Assumptions & Limitations

- Asset returns are calculated using logarithmic returns.
- Portfolio weights are fixed and assumed to be rebalanced daily.
- Parametric and Monte Carlo methods assume normal return distributions.
- Historical 10-day returns use overlapping windows, reducing the number of independent observations.
- Volatility and correlations are estimated using historical data and assumed constant within each estimation window.
- Backtesting uses only information available before each trading day to avoid look-ahead bias.
- The Kupiec test evaluates exception frequency but does not test exception independence or clustering.
- Yahoo Finance is used as the data provider; the portfolio is hypothetical.

## Tech Stack

Python | NumPy | pandas | SciPy | Matplotlib | yfinance

## How to Run

**Google Colab (Recommended)**

1. Open the notebook in Google Colab.
2. Run all cells sequentially.
3. Review the generated tables and visualisations.
4. Access exported results in the `outputs/` directory.

[Open in Google Colab](https://colab.research.google.com/github/YOUR_USERNAME/VaR_project/blob/main/var_analysis.ipynb)

To analyse another portfolio, modify the `PORTFOLIO` dictionary in the Inputs section. Ensure the weights sum to 100%.

## Repository Structure

```text
VaR_project/
│
├── var_analysis.ipynb
├── outputs/
│   ├── prices.csv
│   ├── var_results.csv
│   ├── backtest_results.csv
│   └── generated charts and tables
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Author

**Abhishek Upadhyay**  
B.Com | FRM Part I Candidate

[LinkedIn](https://www.linkedin.com/in/abhishek-upadhyay-221660277)

*Disclaimer: This project is for educational purposes only and does not constitute investment advice.*
LR_{POF}\sim\chi^2(1)
\]

A p-value below 0.05 indicates rejection of the model at the 5% significance level.

*Note: Primary VaR analysis uses a 10-day horizon, while backtesting evaluates 1-day VaR using a rolling 250-day estimation window.*
