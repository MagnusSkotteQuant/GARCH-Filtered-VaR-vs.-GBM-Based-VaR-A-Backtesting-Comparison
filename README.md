# VaR Estimation Under Volatility Clustering: GARCH-Filtered Historical Simulation vs. GBM-Based Parametric Approach

## Overview

This repository contains the code and analysis for a quantitative study comparing two Value-at-Risk (VaR) estimation methodologies applied to an equity index. The central question is whether explicitly modeling volatility clustering via a GARCH(1,1) filter produces statistically superior VaR forecasts relative to the constant-volatility assumption embedded in the GBM-based parametric approach.

## Methodology

**GARCH(1,1)-Filtered Historical Simulation**  
Returns are standardized using conditional volatility estimates from a GARCH(1,1) model. Standardized residuals are drawn from the empirical distribution, then rescaled by the current conditional volatility forecast to produce forward-looking VaR estimates. This approach relaxes the normality assumption and captures time-varying volatility dynamics.

**GBM-Based Parametric VaR**  
Assumes log-returns follow a geometric Brownian motion with constant drift and volatility, yielding a closed-form normal VaR estimate. Volatility is estimated from a rolling historical window.

## Backtesting Framework

Both models are evaluated using formal statistical backtests:
- **Kupiec (1995) POF test** — tests whether the observed exception rate is consistent with the nominal confidence level
- **Christoffersen (1998) interval forecast test** — tests both unconditional coverage and independence of VaR exceptions

## Data

Equity index returns — [index name and sample period]

## Repository Structure
```
├── data/               # Raw and processed return series
├── notebooks/          # Jupyter notebooks with full analysis and output
├── src/                # Python modules (GARCH estimation, VaR calculation, backtests)
├── results/            # Backtest output tables and violation plots
└── paper/              # Written report (PDF)
```

## Dependencies
```
arch
numpy
pandas
scipy
matplotlib
statsmodels
```

Install via `pip install -r requirements.txt`

## Key Findings

[To be updated upon completion]

## Reference

Rasmussen, M. (2026). *VaR Estimation Under Volatility Clustering: GARCH-Filtered Historical Simulation vs. GBM-Based Parametric Approach*. Independent Study, Aarhus University BSS.
