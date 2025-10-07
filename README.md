# Backtester doc

The Backtester has an `action` class that manages multiple simultaneous trading actions including entries, exits, position sizing, cost calculations, and journaling. It supports margin and brokerage fee computations with detailed trade tracking.

---

## Imports

- `datetime as dt` — Date and time utilities (imported but unused).
- `pandas as pd` — Data manipulation with DataFrames.
- `numpy as np` — Numerical operations.
- `Literal` from `typing` — For type hinting method parameters.

---

## Class: `action`

### Initialization

init(self, data: pd.DataFrame, margin: float = 0.2, initialCapital: float = 10000)

- **data**: Market data DataFrame (columns like open, high, low, close, volume).
- **margin**: Margin fraction, default 0.2 (20%).
- **initialCapital**: Starting capital amount, default 10,000.

Initializes:

- Trade tracking variables (IDs, quantities, prices, PnL, capital).
- `openQuantity`: DataFrame tracking currently open trades.
- `journal`: DataFrame to log trades with columns for entry, exit, PnL, charges, and comments.

---

### Methods

#### `updateJournal`

updateJournal(self, index, addRow=True, **kwargs)

Updates the trade journal at a specific index.

- `addRow=True`: Adds a new row with columns and values from keyword arguments.
- `addRow=False`: Updates existing rows.
- Prints warnings for unknown columns.

---

#### `costCalc`

costCalc(self, dir, price, qty, margin)

Calculates trade costs including margin and brokerage charges.

- **dir**: Trade direction (+1 long, -1 short).
- **price**: Price per unit.
- **qty**: Quantity traded.
- **margin**: Margin fraction.

Returns tuple:

- `totalCost`: Margin + charges.
- `totalCharges`: Sum of all fees (brokerage, STT, GST, etc.).
- `reqMargin`: Margin money required.

Includes fixed brokerage, taxes, exchange fees, stamp duty, and GST.

---

#### `openQty`

openQty(self, intent: Literal["peek", "push"], tradeID, dir=0, enp=None, qty=None, sl=None, tgt=None)

Tracks open trades.

- **intent**: 
  - `"peek"`: returns details of an open trade by `tradeID`.
  - `"push"`: updates or adds a trade record.
- Updates quantity, stop-loss (sl), and target (tgt).
- Deletes trades if quantity is zero.

Returns trade detail tuple when peeking.

---

#### `entry`

entry(self, index, dir: int, enp: float, sl: float = np.NaN, tgt: float = np.NaN, qty: int = 1)

Attempts to enter a trade if capital suffices.

- Deducts required margin and charges.
- Generates new trade ID.
- Updates open trades and journal.
- Logs low funds if capital is insufficient.

Returns the new trade ID.

---

#### `exit`

exit(self, index, tradeID: int, exp: float, qty: int = 1, exitComment: str = "")

Exits existing trade partially or fully.

- Retrieves entry details.
- Calculates PnL and exit charges.
- Releases margin and updates capital.
- Updates open trades and journal.

Returns exited trade's ID.

---

#### `exitMonitor`

exitMonitor(self, index)

Monitors open trades for stop-loss or target hits at the current market index.

- Compares current high/low price to stop-loss and target.
- Handles simultaneous hits and edge cases.
- Exits trades or flags manual intervention.
- Updates journal comments accordingly.

Returns trade ID if an exit occurs.

---

#### `undoTrade`

undoTrade(self, tradeID)

Reverses a trade by closing it and refunding margin.

- Adds entry cost back to capital.
- Sets open trade quantity to zero.

Returns undone trade ID.

---

#### `createPlotData`

createPlotData(self)

Generates enriched DataFrame combining market candles and trade execution data for plotting.

- Merges journal data onto market data.
- Adds columns like entry/exit IDs, prices, direction, PnL, charges, capital, drawdown.

Returns combined DataFrame.

---

## Summary

- Manages multi-trade lifecycle with unique IDs and position tracking.
- Calculates real trading costs inclusive of taxes and fees.
- Maintains comprehensive trade journaling for backtesting or live tracking.
- Supports automated monitoring of stop-loss and target exits.
- Enables undoing trades and creating visualization-ready data.

---

This documentation provides an overview of the `action` class capabilities, methods, and intended usage. For usage examples or further details, please refer to source code comments or request additional documentation.
