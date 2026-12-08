# Backtester Documentation

## What is the repository about?
This repository contains a Python-based trading strategy backtesting engine, implemented in a Jupyter Notebook (Backtester.ipynb).

Its primary purpose is to simulate trades on historical market data and maintain a record of trading activity, including capital, transaction charges, profit/loss, and stop-loss/target execution.

The central component is an action class that manages individual trades and supports multiple simultaneously open trades.

The main functionality includes:
1. Opening long (buy) and short (sell) positions.
2. Managing multiple trades using unique trade IDs.
3. Tracking quantities, entry prices, stop-loss and target prices.
4. Calculating trading costs, brokerage, taxes and margin.
5. Closing trades fully or partially.
6. Monitoring stop-loss and target conditions using candle high/low prices.
7. Maintaining a trade journal.
8. Reversing trades when stop-loss and target conditions create ambiguous outcomes.
9. Preparing trade data for plotting.
The implementation uses Python, Pandas and NumPy. 
GitHub+1


In short: This is a trade execution and accounting engine for backtesting trading strategies, rather than a complete ready-to-run backtesting application.

---
## Overview Action Class

The `action` class manages and executes multiple simultaneous trades within backtesting of trading strategies. It handles trade entries, exits, position sizing, margin calculations, execution costs, and maintains a detailed trade journal for analysis. It is designed to track multiple open trades, compute profits and losses including charges, and update capital accordingly.



## Class Initialization

`action(data: pd.DataFrame, margin: float = 0.2, initialCapital: float = 10000)`


- **data**: Historical market data (OHLCV) as a pandas DataFrame with index as datetime or any unique identifier.
- **margin**: Margin requirement multiplier for position sizing (default 0.2 means 20% margin).
- **initialCapital**: Starting capital available for trading (default 10,000 units).

Initializes internal variables, trading journal (pandas DataFrame), and a tracker for open trades.

---

## Main Methods

### updateJournal

- **Internal use only**: Updates or appends trade details in the journal at a given index.

- Args:
  - `index`: The index (usually a datetime) at which to add or update the journal.
  - `addRow` (bool): If True, append a new row; if False, update existing row fields.
  - `kwargs`: Key-value pairs of journal columns and their values.

- **Notes**:
  - This method is for internal journal management. It is not intended for direct user invocation.

### openQty
`openQty(intent: Literal["peek", "push"], tradeID, dir: int = 0, enp: float = None, qty: int = None, sl: float = None, tgt: float = None)`

- **Internal use only**: Manages tracking of open trades and their quantities.

- Args:
  - `intent`:
    - `"peek"`: Returns current open trade info for `tradeID`.
    - `"push"`: Updates or adds open trade info for `tradeID`.
  - `tradeID` (int): Unique identifier of the trade.
  - `dir` (int): Trade direction (used when pushing a new trade).
  - `enp` (float): Entry price.
  - `qty` (int): Quantity.
  - `sl` (float): Stop loss price.
  - `tgt` (float): Target price.

- **Notes**:
  - This method maintains the open trade positions.
  - It removes trades with zero quantity automatically.

### costCalc

`costCalc(dir, price, qty, margin)`

- Calculates total cost and charges of a trade.
- Includes margin, brokerage, STT tax, exchange charges, SEBI fees, stamp duty, and GST.
- Inputs:
  - `dir`: Trade direction (+1 for buy/long, -1 for sell/short).
  - `price`: Entry or exit price.
  - `qty`: Quantity of shares/contracts.
  - `margin`: Margin percentage.
- Returns `(totalCost, totalCharges, requiredMargin)`.

### entry
`entry(index, dir:int, enp: float, sl: float = None, tgt: float = None, qty: int = 1)`

- Enters a new trade if available capital covers total cost.
- Updates capital, journal, trade ID, and open quantities.
- Parameters:
  - `index`: Data index corresponding to the trade.
  - `dir`: Trade direction (+1 buy, -1 sell).
  - `enp`: Entry price.
  - `sl`: Stop loss price (optional).
  - `tgt`: Target price (optional).
  - `qty`: Quantity to trade (default 1).
- Returns the assigned trade ID.

### exit

`exit(index, tradeID: int, exp: float, qty: int = 1, exitComment: str = "")`

- Exits a specified quantity of an open trade at price `exp`.
- Computes PnL (gross and net), updates capital and journal.
- Parameters:
  - `index`: Data index for the exit.
  - `tradeID`: The trade to exit.
  - `exp`: Exit price.
  - `qty`: Quantity to exit (default 1).
  - `exitComment`: Optional textual comment for the journal.

### exitMonitor
`exitMonitor(index)`

- Monitors all open trades for stop loss (SL) or target (TGT) price touches on given index.
- Automatically triggers exits or flags manual intervention when SL and TGT are reached simultaneously.
- Uses current candle high/low prices to compare with SL and TGT levels.
- Calls `exit()` or `undoTrade()` as needed.

### undoTrade
`undoTrade(tradeID)`

- Internal method to reverse a trade when conflicting SL and TGT touches occur.
- Restores initial capital by refunding margin and charges.
- Closes the open trade by zeroing its quantity.

### createPlotData
`createPlotData()`

- Returns a DataFrame combining original OHLCV data with trade signals and metrics from the journal.
- Adds columns like `entry_ID`, `entry_price`, `exit_ID`, `exit_price`, `direction`, `quantity`, `gross_pnl`, `charges`, `net_pnl`, `capital`, `dd`.
- Useful for plotting trade executions alongside price data.

---

## Example Usage
``` python
import pandas as pd

# Sample OHLCV dataframe with datetime index
data = pd.DataFrame({
    'open': [100, 105, 110],
    'high': [110, 108, 112],
    'low': [95, 102, 106],
    'close': [105, 107, 111],
    'volume': [1000, 1500, 1300]
}, index=pd.to_datetime(['2025-01-01', '2025-01-02', '2025-01-03']))
data.index.name = 'date'

# Create instance of the action class
backtester = action(data, margin=0.2, initialCapital=10000)

# Enter a long trade on first day
trade_id = backtester.entry(index=pd.Timestamp('2025-01-01'), dir=1, enp=100, sl=95, tgt=110, qty=10)

# Monitor exit conditions on second day
backtester.exitMonitor(index=pd.Timestamp('2025-01-02'))

# Exit trade manually on third day price 111
backtester.exit(index=pd.Timestamp('2025-01-03'), tradeID=trade_id, exp=111, qty=10)

# Get combined data for visualization
plot_data = backtester.createPlotData()
print(plot_data)

```
