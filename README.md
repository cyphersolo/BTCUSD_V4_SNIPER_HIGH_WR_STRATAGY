# BTCUSD V4 Sniper High-WR Strategy (`Pine Script v6`)

A non-repainting **Pine Script v6** strategy (`BTCUSD_V4_SNIPER_HIGH_WR_STRATAGY.pine`) designed for **BTCUSD** on the **30-minute (`30m`)** chart. Instead of chasing breakouts, it enters pullbacks and short-term mean-reversion dips **only in the direction of the 4-hour (`4H`) EMA 50 trend**, with fee-aware `1:1` risk management and leverage-capped sizing.

---

## How the Strategy Works

```text
  4H EMA 50 Bias (Closed Bar)
        │
        ├─── Bullish (4H Close > 4H EMA 50 & Rising)
        │       ├── Engine A (BB + RSI2): Low <= BB Lower(20, 2.0) + RSI(2) <= 15 + Bullish Close
        │       └── Engine B (EMA20 PB):  ADX(14) >= 25 + Close > EMA50 + EMA20 > EMA50 + Dip to EMA20 + Reclaim (Body >= 45%)
        │
        └─── Bearish (4H Close < 4H EMA 50 & Falling)
                ├── Engine A (BB + RSI2): High >= BB Upper(20, 2.0) + RSI(2) >= 85 + Bearish Close
                └── Engine B (EMA20 PB):  ADX(14) >= 25 + Close < EMA50 + EMA20 < EMA50 + Rally to EMA20 + Reject (Body >= 45%)
```

### 1. Higher-Timeframe Trend Filter (`4H EMA 50`)
- Pulls the **last closed `4H` bar** (`[close[1], ema[1], ema[2]]`) using `request.security(..., lookahead = barmerge.lookahead_on)` so signals **never repaint**.
- **Longs** require `4H Close > 4H EMA 50` and `4H EMA 50 >= prior 4H EMA 50`.
- **Shorts** require `4H Close < 4H EMA 50` and `4H EMA 50 <= prior 4H EMA 50`.

### 2. Dual High-Win-Rate Entry Engines
By default, **Strategy Mode** runs **`Combined (BB RSI2 + EMA20 PB)`** (you can also isolate either engine in Settings):

| Engine | BUY Condition (inside 4H Uptrend) | SELL Condition (inside 4H Downtrend) |
|---|---|---|
| **A. BB + RSI(2) Sniper** | Price touches/pierces lower **Bollinger Band `(20, 2.0)`**, **`RSI(2) <= 15`**, and candle closes bullish (`close > open`). | Price touches/pierces upper **Bollinger Band `(20, 2.0)`**, **`RSI(2) >= 85`**, and candle closes bearish (`close < open`). |
| **B. EMA 20 Trend Pullback** | **`ADX(14) >= 18`**, `Close > EMA 50`, `EMA 20 > EMA 50`, low dipped to `EMA 20` within last 3 bars, candle reclaims `EMA 20` with `body >= 35%` of range. | **`ADX(14) >= 18`**, `Close < EMA 50`, `EMA 20 < EMA 50`, high rallied to `EMA 20` within last 3 bars, candle closes below `EMA 20` with `body >= 35%` of range. |

### 3. Session, Volatility & Trade-Limit Filters (24/7 Active Default)
- **24/7 Every Hour:** Session & weekend filters are **OFF by default** so the strategy runs every hour of every day (you can still enable `08:00–21:00 UTC` or weekend skip in Settings).
- **Flash-Wick Filter:** Skips signal candles whose High–Low range exceeds `2.5 × ATR(14)`.
- **Frequency Guard:** Up to **`12` trades per UTC day** and a **`1`-bar cooldown** after any exit.

### 4. Risk Management, Fee-Safe Stops & Exits
- **Stop-Loss (`SL`):** `2.0 × ATR(14)`. Signals with an SL tighter than `0.30%` (`0.25%` on `15m`) or wider than `4.50%` are skipped so exchange fees don't erode `1:1` expectancy.
- **Take-Profit (`TP`):** Default **`1:1.0` R:R** (`tpR = 1.0`, adjustable from `0.6` to `3.0`).
- **Position Sizing:** Risks **`1.0%` of equity** per trade (factoring in a `0.04%` round-trip fee buffer) and caps notional exposure at **`3.0×` max leverage** (`1.0×` for spot) to prevent margin calls.
- **Time Stop:** Closes stale open positions after **`36` bars** (`18` hours on `30m`).
- **Backtest Assumptions:** `initial_capital = $10,000`, `0.02%` commission per side, `2` ticks slippage.

### 5. Chart Visuals
- Solid **orange** (`#FF9800`) entry line and **`BUY 1.0R` / `SELL 1.0R`** labels.
- Translucent **red SL** and **blue TP** boxes stretched across the active trade.
- Live **top-right dashboard** showing timeframe, R:R, `4H EMA 50` bias, `ADX(14)`, current SL%, trades, win rate, profit factor, max drawdown, and net P/L.

---

## Observed TradingView Backtest Results (`CRYPTO:BTCUSD`, `Jan 1 – Dec 25, 2026`)

| Timeframe | Trades | Win Rate | Profit Factor | Total P/L | Max Drawdown |
|---|---:|---:|---:|---:|---:|
| **`30m` (Recommended)** | **150** | **57.33% (`86/150`)** | **1.28** | **`+$1,771.33 (+17.71%)`** | **5.96% (`$627.64`)** |
| `1H` | 122 | 50.82% (`62/122`) | 0.94 | `-$336.21 (-3.36%)` | 14.70% (`$1,553.63`) |

> **Note:** Backtested results depend on exchange feed, spread, and fee tier (`0.02%`/side maker assumed). Always verify with your broker/exchange's real fees on a paper/demo account before trading live capital.

---

## How to Use in TradingView
1. Open **BTCUSD** (e.g., `CRYPTO:BTCUSD`, `BITSTAMP:BTCUSD`, or `BINANCE:BTCUSDT`) on the **`30m`** timeframe.
2. Open **Pine Editor**, paste the contents of `BTCUSD_V4_SNIPER_HIGH_WR_STRATAGY.pine`, and click **Add to chart**.
3. Open **Strategy Tester** → **Properties (⚙️)** and adjust `Commission` to match your real exchange fee tier.
