# Fama-French 3-Factor Portfolio Attribution Model

## Motivation & Objective
Retail investors often evaluate portfolios solely on raw historical returns, overlooking downside tail risk and whether performance stems from genuine stock selection (*alpha*) or passive factor exposure. This project bridges textbook econometrics and real-world portfolio analytics by using live market data to attribute excess returns across systematic risk factors.

## Key Results (Jan 2024 – Jun 2026, 603 Trading Days)
- **Portfolio**: `NVDA` (25%), `AMR` (15%), `AAPL` (20%), `MSFT` (20%), `SPY` (20%)
- **R-squared**: 0.735 (Adjusted R-squared: 0.734)
- **Market Beta (`Mkt-RF`)**: 1.1463 (*p* < 0.001) — higher systematic sensitivity than the broader market.
- **Size Factor (`SMB`)**: -0.1300 (*p* = 0.006) — significant tilt toward **Large-Cap** equities.
- **Value Factor (`HML`)**: -0.3033 (*p* < 0.001) — significant tilt toward **Growth** over Value equities.
- **Daily Alpha (`const`)**: 0.00008 (*p* = 0.791) — statistically insignificant, indicating returns were driven primarily by market and factor exposures rather than idiosyncratic alpha.

## Data Sources & Tools
- **Python**: `yfinance`, `pandas_datareader`, `statsmodels`, `pandas`, `numpy`, `matplotlib`
- **Data**: Yahoo Finance (daily adjusted close prices) & Kenneth French Data Library (Fama-French 3 Factors)

## Limitations & Next Steps
- Does not account for Momentum (`MOM`), Profitability (`RMW`), or Investment (`CMA`) factors (Fama-French 5-Factor model).
- Assumes constant factor loadings over time and omits transaction costs.
