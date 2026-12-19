# Risk-Parity Portfolio Analysis

Builds and evaluates a risk-parity portfolio across front-month futures for the S&P 500,
10-year Treasuries, gold, and the US dollar index, using `yfinance`, `pandas`, and `matplotlib`.

## Approach

`risk_parity_portfolio_analysis.ipynb` walks through:

1. Downloading daily front-month futures data (`ES=F`, `ZN=F`, `GC=F`, `^NYICDX`) via `yfinance`
2. Resampling to month-end to reduce noise
3. Cleaning (forward-filling and dropping remaining NaNs) and computing arithmetic returns
4. Computing risk-parity weights from a 36-month rolling inverse-volatility scheme, shifted by
   one period to avoid look-ahead bias
5. Calculating the risk-parity portfolio's returns
6. Evaluating performance: annualized return, annualized volatility, skewness, kurtosis, maximum
   drawdown, Sharpe ratio, Sortino ratio, and Calmar ratio
7. Visualizing cumulative returns vs. drawdown, and portfolio composition over time (stacked area)

## Results

Over the backtested period (2003-10 to present), the risk-parity portfolio produced:

| Metric | Value |
|---|---|
| Annualized Mean Return | 3.47% |
| Annualized Volatility | 3.67% |
| Skewness | 0.10 |
| Kurtosis | 1.23 |
| Maximum Drawdown | -5.34% |
| Sharpe Ratio | 0.95 |
| Sortino Ratio | 1.54 |
| Calmar Ratio | 0.65 |

A sub-1 Sharpe ratio paired with a shallow maximum drawdown reflects risk parity's core trade-off:
down-weighting volatile assets (equities) and up-weighting calmer ones (Treasuries) trims upside in
exchange for a materially smoother equity curve.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy yfinance matplotlib jupyter
jupyter notebook risk_parity_portfolio_analysis.ipynb
```
