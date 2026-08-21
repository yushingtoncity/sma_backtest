# sma_backtest

An early learning exercise from November 2025, kept for progression history. This is a single Jupyter notebook that downloads daily SPY bars for 2015–2024 with yfinance and runs two simple rule-based experiments: long-or-in-cash when price is above a simple moving average (windows 20, 50, 100, 200), and a fast/slow SMA crossover sweep (fast 10/20/50 against slow 100/200). Signals are lagged one day before being applied to close-to-close returns, and each variant is compared with buy-and-hold on final equity, annualized Sharpe ratio, and maximum drawdown.

This is not a strategy claim. The parameter sweep is entirely in-sample — every window choice is evaluated on the same decade it was picked from — there is no transaction cost or slippage modeling, and no variant beat buy-and-hold over the period (noted in the notebook itself). The notebook is kept as-is as a record of where I started.
