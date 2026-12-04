## Methodology

### 1. Parametric VaR (Variance-Covariance)

Assumes normally distributed portfolio returns.

\[
VaR=-V\left[e^{\mu h+z_{\alpha}\sigma\sqrt{h}}-1\right]
\]

A zero-mean variant is also calculated by setting \(\mu=0\).

### 2. Historical Simulation VaR

Uses actual historical rolling portfolio returns without assuming a specific probability distribution.

\[
VaR_{\alpha}=-V\times Q_{1-\alpha}(R_h)
\]

### 3. Monte Carlo VaR

Simulates correlated asset returns using a multivariate normal distribution.

\[
\mathbf{R}\sim N(\boldsymbol{\mu}h,\boldsymbol{\Sigma}h)
\]

\[
P\&L=V\sum_{i=1}^{n}w_i(e^{R_i}-1)
\]

VaR is estimated from the lower percentile of simulated portfolio P&L.

### 4. Expected Shortfall (ES)

Measures the average loss beyond the VaR threshold.

\[
ES_{\alpha}=-E[P\&L\mid P\&L\leq -VaR_{\alpha}]
\]

### 5. Kupiec POF Backtesting

Tests whether the observed frequency of VaR exceptions is consistent with the expected exception rate.

\[
LR_{POF}=-2\ln\left[
\frac{(1-p)^{n-x}p^x}
{(1-\hat p)^{n-x}\hat p^x}
\right]
\]

\[
LR_{POF}\sim\chi^2(1)
\]

A p-value below 0.05 indicates rejection of the model at the 5% significance level.

*Note: Primary VaR analysis uses a 10-day horizon, while backtesting evaluates 1-day VaR using a rolling 250-day estimation window.*
