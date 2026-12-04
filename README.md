# Portfolio Value at Risk (VaR) – Indian Equity & ETF Portfolio

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/0fasana/VaR_project/blob/main/var_analysis.ipynb)

**Historical, Parametric & Monte Carlo VaR | Expected Shortfall (ES) | Kupiec POF Backtesting**

A quantitative market risk analysis in Python evaluating a hypothetical **₹10,00,000 (₹10 lakh)** portfolio of Indian NSE equities and ETFs. The project benchmarks three standard Value at Risk (VaR) methodologies over a Basel-standard 10-day horizon, quantifies tail risk via Expected Shortfall, and validates model accuracy out-of-sample using Kupiec's Proportion of Failures (POF) backtest.

---

## Key Findings

*Based on 1,234 daily observations (Dec 2021 – Dec 2026) with an annualized portfolio volatility of **11.70%**.*

* **Headline Convergence at 99% VaR:** All three methodologies estimate a 10-day 99% VaR of roughly **₹49,000 (~4.9% of portfolio value)**—Parametric at ₹49,022, Historical at ₹49,680, and Monte Carlo at ₹48,751.
* **Fat Tails Exposed at 95% VaR:** Historical VaR (₹35,661) exceeds Parametric VaR (₹33,799) by ~₹1,860, reflecting empirical skewness and heavier tail losses than a normal distribution predicts.
* **Tail Risk Beyond VaR (Expected Shortfall):** At the 99% confidence level, Expected Shortfall ranges from **₹56,210 to ₹57,905**, exceeding VaR by ₹7,400–₹8,200 across models.
* **Drift / Mean Assumption Impact:** Excluding expected daily drift (zero-mean parametric VaR) increases the 10-day 99% VaR estimate by **₹3,746** (to ₹52,768), demonstrating conservative risk practice.
* **Out-of-Sample Backtest (1-Day 99% VaR over 983 Trading Days):** Against ~10 expected exceptions, Parametric VaR recorded **18 exceptions** and was rejected by the Kupiec test ($p = 0.019$). Monte Carlo recorded **16 exceptions** ($p = 0.070$, borderline), while Historical Simulation recorded **12 exceptions** ($p = 0.500$, passed). All three models passed at the 95% confidence level.

---

## Portfolio Composition

| Ticker | Asset / Sector | Weight | Allocation (₹) |
|---|---|---:|---:|
| `NIFTYBEES.NS` | Nifty 50 ETF (Broad Market) | 20% | ₹2,00,000 |
| `RELIANCE.NS` | Energy | 15% | ₹1,50,000 |
| `HDFCBANK.NS` | Banking & Financials | 15% | ₹1,50,000 |
| `TCS.NS` | Information Technology | 15% | ₹1,50,000 |
| `GOLDBEES.NS` | Gold ETF (Safe-Haven Hedge) | 15% | ₹1,50,000 |
| `ITC.NS` | FMCG | 10% | ₹1,00,000 |
| `SUNPHARMA.NS` | Pharmaceuticals | 10% | ₹1,00,000 |
| **Total** | | **100%** | **₹10,00,000** |

* **Data Source:** 5 years of adjusted daily closing prices via Yahoo Finance (`yfinance`).
* **Risk Horizon & Confidence:** 10-trading-day horizon across 90%, 95%, and 99% confidence levels.

---

## Methodology

### 1. Parametric VaR (Variance-Covariance)
Assumes log returns follow a normal distribution, scaling daily mean return linearly with time ($T$) and volatility with $\sqrt{T}$:

$$\text{VaR}_{\alpha} = -V_0 \left( \exp\left(\mu_d T + z_{1-\alpha}\sigma_d\sqrt{T}\right) - 1 \right)$$

Includes both a drift-adjusted model and a **zero-mean** ($\mu_d = 0$) regulatory variant.

### 2. Historical Simulation VaR
Non-parametric approach using empirical rolling 10-day cumulative portfolio returns. Captures historical fat tails and asset co-movements without distributional assumptions.

### 3. Monte Carlo Simulation VaR
Generates **100,000** correlated 10-day asset log-return scenarios drawn from a multivariate normal distribution $\mathcal{N}(\boldsymbol{\mu}T, \boldsymbol{\Sigma}T)$, converts to simple returns, and aggregates portfolio P&L.

### 4. Expected Shortfall (ES / CVaR)
Measures the expected loss conditional on the loss exceeding the VaR threshold, addressing VaR's inability to capture tail severity.

### 5. Kupiec POF Backtesting
Evaluates 1-day VaR accuracy out-of-sample using a **250-day rolling estimation window** (10,000 daily simulations for Monte Carlo) at a 5% significance level:

$$LR_{\text{POF}} = -2 \ln \left( \frac{(1-p)^{N-x} p^x}{(1-\hat{p})^{N-x} \hat{p}^x} \right) \sim \chi^2(1)$$

where $p = 1 - \alpha$ is the expected exception rate, $x$ is observed exceptions over $N$ days, and $\hat{p} = x/N$. A $p$-value $< 0.05$ rejects the model.

---

## Repository Structure

```text
VaR_project/
├── var_analysis.ipynb        # Main analysis, backtesting, and visualization notebook
├── outputs/
│   ├── prices.csv            # Cached adjusted closing prices for exact reproducibility
│   └── *.png / *.csv         # Generated VaR/ES tables, P&L distributions, and backtest charts
└── README.md
```

---

## How to Run

1. **Google Colab:** Click the **Open In Colab** badge at the top of this page and run all cells.
2. **Local Execution:**
   ```bash
   git clone [https://github.com/0fasana/VaR_project.git](https://github.com/0fasana/VaR_project.git)
   cd VaR_project
   pip install numpy pandas scipy matplotlib yfinance jupyter
   jupyter notebook var_analysis.ipynb
   ```
   *Note: Set `USE_SAVED_PRICES = False` in Section 1 to fetch live market prices instead of using the cached dataset.*

---

## Key Assumptions & Limitations

* **Return Aggregation:** Daily asset simple returns are weighted assuming daily rebalancing to fixed target weights, then converted to log returns for multi-day compounding.
* **Overlapping Windows:** Rolling 10-day historical windows share 9 of 10 days, yielding ~122 non-overlapping observations over 5 years and increasing tail-quantile estimation variance.
* **Distributional & Volatility Stationarity:** Parametric and Monte Carlo models assume multivariate normality and constant covariance within each estimation window, underestimating volatility clustering during stress regimes.
* **Backtest Scope:** Backtesting evaluates 1-day VaR rather than 10-day VaR to preserve sample size ($N = 983$). Kupiec's POF test checks unconditional coverage (exception frequency) but does not test for exception clustering (conditional coverage).

---

## Author

**Abhishek Upadhyay**  
B.Com | FRM Part I Candidate  
[LinkedIn](https://www.linkedin.com//in/abhishek-upadhyay-221660277/) *(replace with your profile URL)*

*Disclaimer: This project is developed for educational and quantitative research purposes only and does not constitute financial or investment advice.*
