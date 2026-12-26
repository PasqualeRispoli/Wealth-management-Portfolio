# Three-Asset Retirement Portfolio

How closely can a portfolio track its target weights using only new contributions, without selling any holdings? The [Jupyter notebook](retirement_portfolio_skfolio_v1.0.0.ipynb) compares 20 allocations using historical data and the same set of simulated scenarios.

## Getting started in VS Code

If you already have `myvenv` set up, open the notebook and click **Select Kernel** in the upper-right corner. Choose **Python 3.12 (retirement-skfolio)** or select `myvenv\Scripts\python.exe` in the project folder. Your system-wide Python 3.12 installation may have different packages.

For a fresh installation on Windows, install Python 3.12 and the Python and Jupyter extensions for VS Code. Then run the following commands in PowerShell from the project folder.

```powershell
py -3.12 -m venv myvenv
.\myvenv\Scripts\python.exe -m pip install "skfolio==1.0.0" "yfinance==1.6.0" numpy pandas scipy matplotlib plotly ipykernel
.\myvenv\Scripts\python.exe -m ipykernel install --user --name retirement-skfolio --display-name "Python 3.12 (retirement-skfolio)"
```

The [requirements.txt](requirements.txt) file lists only some of the dependencies. The installation command above also includes the packages needed to download data, create charts and optimise portfolios.

Select the kernel, restart it and click **Run All**. In Section 1, check that the path printed after `Python:` points to `myvenv`. Downloading prices from Yahoo Finance requires an internet connection. Running the notebook again may overwrite previous results.

## Default portfolio and contributions

Section 2 of the notebook defines the instruments and plan parameters.

| Asset | Yahoo Finance ticker | Initial weight |
|---|---|---:|
| Global equities | `IUSQ.DE` | 65% |
| Global bonds hedged to EUR | `EUNA.DE` | 25% |
| Physical gold | `EGLN.L` | 10% |

The plan starts with **€30,000** and adds **€600 each quarter**. Each time a contribution arrives, the algorithm calculates which purchases will bring the portfolio closer to its target weights.

The notebook compares this approach with splitting each contribution in proportion to the initial weights. It also tests different contribution frequencies while keeping total annual contributions fixed at €2,400.

## Where to find the results

The notebook saves tables and charts in [output_portfolio/](output_portfolio/). Start with [primary_decision_table.csv](output_portfolio/primary_decision_table.csv) to compare the median and 5th percentile of simulated terminal wealth with each allocation’s historical maximum drawdown.

| File or folder | Contents |
|---|---|
| `primary_65_25_10_*.csv` | Portfolio value, weights and purchases over time for the reference allocation |
| [historical_allocation_grid.csv](output_portfolio/historical_allocation_grid.csv) | Historical results for alternative allocations |
| [vine_future_allocation_grid.csv](output_portfolio/vine_future_allocation_grid.csv) | Distribution of terminal wealth across 2,000 simulated 30-year paths |
| `secondary_*.csv` | Portfolio weights, stability measures and any solver errors for the optimised strategies |
| [robustness/](output_portfolio/robustness/) | Tests on periods following those used to fit the models |
| [extended_backtest/](output_portfolio/extended_backtest/) | Longer historical series built with proxy instruments, including data sources |
| [crisis_simulation/](output_portfolio/crisis_simulation/) | Losses and recovery times across 5,000 five-year crisis scenarios |
| [images/](output_portfolio/images/) | Charts and interactive HTML diagnostics for the vine copula |

## Interpreting the results

- **Time-weighted return (TWR)** measures strategy performance after removing the effect of contributions.
- **XIRR** measures the annualised return from the investor’s perspective, accounting for the amount and timing of each cash flow.
- **PAC gap** measures how far the portfolio weights deviate from their targets after each round of purchases.

The vine copula models dependence between asset returns. The 30-year simulation assumes that daily returns are independent from one day to the next. The crisis simulation uses historical blocks of 21 trading days and measures recovery using TWR so that new contributions cannot make the portfolio appear to recover sooner.

Simulation results depend on the available data and model assumptions. If results are missing for a secondary strategy, check the `*failures.csv` files before assessing its stability.
