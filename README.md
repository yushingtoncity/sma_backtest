# sma_backtest

An early learning exercise from November 2025, kept for progression history. This is a single Jupyter notebook that downloads daily SPY bars for 2015–2024 with yfinance and backtests one rule: hold SPY when the close is above its 50-day simple moving average, otherwise sit in cash. The signal is lagged one day (`shift(1)`) before being applied to close-to-close returns, so no bar trades on same-day information. The strategy's equity curve is plotted against buy-and-hold and the two final equity values are printed.

As saved, the notebook's output shows the strategy ending the decade at 1.78x versus 3.40x for buy-and-hold — the rule underperformed the market it was trying to time. That result is left in place. This is a record of where I started, not a strategy claim.

## Limitations

- One instrument, one window, one period: only SPY, only a 50-day SMA, only 2015–2024. Nothing was validated out of sample.
- No transaction costs or slippage are modeled; real trading costs would lower the strategy's return further.
- Cash days earn nothing in the model (no interest while out of the market).
- The lagged signal is applied to the next day's full close-to-close return, which approximates but does not model an actual next-day execution.
- Prices come from yfinance's adjusted feed at the time the notebook was run; re-running it may produce slightly different numbers.
