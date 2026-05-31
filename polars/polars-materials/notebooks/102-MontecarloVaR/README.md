# 102 Monte Carlo VaR

This module teaches a simple Monte Carlo Value-at-Risk pipeline with a column-oriented data approach.

## Notebook Sequence

1. `01-MonteCarloVaR-Index.ipynb`
   - Build one-factor Monte Carlo VaR on the S&P 500 index.
   - Learn return engineering, simulation, and VaR/ES interpretation.

2. `02-MonteCarloVaR-Portfolio.ipynb`
   - Extend to a multi-asset portfolio using company weights and covariance.
   - Learn universe eligibility filtering and matrix simulation.

3. `03-RollingBacktest-IndexVaR.ipynb`
   - Validate forecast quality with rolling VaR exceptions.
   - Learn calibration intuition through breach-rate checks.

## Business Logic (What Decision Problem This Solves)

The business question is:
- "How much can the portfolio lose in one trading day under normal market assumptions?"

Core risk outputs:
- VaR at confidence level alpha: loss threshold exceeded with probability about 1-alpha.
- ES (Expected Shortfall): average loss when losses are beyond VaR.

Business flow in this module:
1. Convert price history into daily returns.
2. Fit simple return distribution assumptions from historical data.
3. Simulate many one-day market scenarios.
4. Convert scenarios into PnL distribution and compute tail metrics.
5. Backtest VaR exceptions to check if model risk estimates are plausible.

## Technical Logic (How It Is Implemented)

### Data and Types

- Input files from `../data/`:
  - `sp500_index.csv`
  - `sp500_stocks.csv`
  - `sp500_companies.csv`
- Processing engine: Polars (lazy scans, filters, joins, group-by, pivot).
- Numeric simulation engine: NumPy arrays.
- Columnar analytics examples: PyArrow arrays/tables.

### Why Column-Oriented Here

This workflow repeatedly applies whole-column operations:
- parse and cast columns (`Date`, `Adj Close`, `Weight`)
- vectorized return formulas over full columns
- group-by aggregations for symbol coverage
- matrix-oriented simulation and quantile extraction

Column orientation is a good fit because:
- transformations are expression-based (few Python loops)
- memory access is efficient for analytical scans
- converting Polars columns to arrays is straightforward for simulation

## Column-Oriented Architecture Diagram

```mermaid
flowchart TD
    A[CSV Sources: index, stocks, companies] --> B[Polars Lazy Scan]
    B --> C[Column Filtering and Type Casting]
    C --> D[Columnar Transformations]
    D --> E[Aggregations and Pivots]
    E --> F[Arrow and NumPy Arrays]
    F --> G[Monte Carlo Simulation]
    G --> H[PnL Distribution]
    H --> I[VaR and ES Metrics]
    I --> J[Rolling Exception Backtest]

    D1[Date alignment] --> D
    D2[Return computation] --> D
    D3[Weight normalization] --> D
```

## Notebook-by-Notebook Mapping

### 01 Index Monte Carlo VaR

Business focus:
- Fast baseline risk number for a broad-market proxy.

Technical focus:
- log returns from index levels
- estimate mu and sigma from history
- simulate one-day returns and compute VaR/ES

### 02 Portfolio Monte Carlo VaR

Business focus:
- Portfolio-level tail loss with approximate constituent weights.

Technical focus:
- enforce data eligibility for symbols with enough observations
- build Date x Symbol return matrix
- compute covariance and run multivariate simulation
- estimate VaR/ES and simple tail contribution view

### 03 Rolling Backtest

Business focus:
- Model governance: check if VaR breaches are close to expected frequency.

Technical focus:
- rolling estimation window
- daily VaR forecast
- realized PnL comparison and breach counting

## Simplifications (Intentional for Teaching)

- Gaussian return assumptions.
- One-day horizon.
- Limited parameter set and minimal calibration complexity.
- Exception counting instead of full statistical test suite.

These simplify understanding while preserving the core relationship between data quality, simulation assumptions, and risk metrics.
