# Portfolio Value at Risk: Indian Equities and ETFs

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/0fasana/VaR_project/blob/main/var_analysis.ipynb)

Historical, Parametric and Monte Carlo VaR, Expected Shortfall and Kupiec backtesting for a hypothetical ₹10 lakh NSE portfolio.

**The question:** which VaR method holds up when tested against actual daily losses?

## Key result: 1-day VaR backtest

983 test days, rolling 250-day window, each estimate using only past data.

| Method | Exceptions at 95% (expected 49.2) | p-value | Exceptions at 99% (expected 9.8) | p-value | 99% result |
|---|---:|---:|---:|---:|---|
| Historical | 60 | 0.124 | 12 | 0.501 | Not rejected |
| Parametric | 56 | 0.326 | 18 | 0.019 | **Rejected** |
| Monte Carlo (normal) | 56 | 0.326 | 16 | 0.070 | Not rejected (borderline) |

All three pass at 95%. At 99%, the two normal-distribution methods record more exceptions than Historical, which is consistent with fat tails.

![Backtest table](outputs/backtest_table.png)

## 10-day 99% risk estimates

| Method | VaR | Expected Shortfall |
|---|---:|---:|
| Historical | ₹49,680 | ₹57,905 |
| Parametric | ₹49,022 | ₹56,498 |
| Monte Carlo | ₹48,751 | ₹56,210 |

Setting the expected return to zero raises Parametric VaR to about ₹52,770.

## Portfolio and data

| Ticker | Exposure | Weight |
|---|---|---:|
| NIFTYBEES.NS | Nifty 50 ETF | 20% |
| RELIANCE.NS | Energy | 15% |
| HDFCBANK.NS | Banking | 15% |
| TCS.NS | IT | 15% |
| GOLDBEES.NS | Gold ETF | 15% |
| ITC.NS | FMCG | 10% |
| SUNPHARMA.NS | Pharma | 10% |

1,234 adjusted daily closes from Yahoo Finance, 6 Dec 2021 to 4 Dec 2026. Annualised portfolio volatility: 11.70%.

## Method

- **Historical:** overlapping 10-day returns, no distribution assumed.
- **Parametric:** normal log returns; mean scaled by time, volatility by its square root.
- **Monte Carlo:** 100,000 correlated multivariate normal scenarios (10,000 per day in the backtest), seed 42.
- **Expected Shortfall:** average loss beyond the VaR threshold.
- **Kupiec test:** checks whether the number of exceptions fits the confidence level (5% significance).
- **Extensions:** the notebook also defines Student-t and Cornish-Fisher estimates.

## Run it

Open in Colab and run all cells. Keep `outputs/prices.csv` to reproduce the figures; a fresh download gives slightly different ones.

## Limitations

- About 122 independent 10-day periods, so the historical 99% tail is uncertain.
- Normality and constant covariance within a window understate tail risk and volatility clustering.
- Only about 10 exceptions are expected at 99%, so the test has limited power.
- Kupiec does not test whether exceptions cluster (Christoffersen would).
- The portfolio assumes daily rebalancing to fixed weights.

*For learning purposes only. Not investment advice.*
