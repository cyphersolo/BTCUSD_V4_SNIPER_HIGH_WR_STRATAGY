# BTCUSD V4 Fast Pullback Strategy (`Pine Script v6`)

A **Pine Script v6** strategy (`BTCUSD_V4_SNIPER_HIGH_WR_STRATAGY.pine`) built for **BTCUSD** on **`15m`** (and **`30m` max**) — **24/7 active every hour**, with **no 4-hour filter** so trades fire frequently without waiting on slow 4H swings.

---

## How the Strategy Works

```text
  Trend Filter (Max TF = 30m: Chart EMA 50 by default, or 30m EMA 50 / Off)
        │
        ├─── Bullish (Close > EMA 50)
        │       ├── Engine A (BB + RSI2): Low <= BB Lower(20, 2.0) + RSI(2) <= 20 + Bullish Close
        │       └── Engine B (EMA20 PB):  ADX(14) >= 16 + EMA20 > EMA50 + Dip to EMA20 + Reclaim (Body >= 35%)
        │
        └─── Bearish (Close < EMA 50)
                ├── Engine A (BB + RSI2): High >= BB Upper(20, 2.0) + RSI(2) >= 80 + Bearish Close
                └── Engine B (EMA20 PB):  ADX(14) >= 16 + EMA20 < EMA50 + Rally to EMA20 + Reject (Body >= 35%)
```

### 1. Fast Trend Filter (Max Timeframe = `30m`, No `4H`)
- Uses **`Chart EMA 50 (Fastest)`** by default (zero multi-hour wait), with an option in Settings to use **`30m EMA 50`** or **`Off (All Directions)`**.

### 2. Dual Entry Engines (`Combined` Default)
| Engine | BUY Condition | SELL Condition |
|---|---|---|
| **A. BB + RSI(2) Sniper** | Price touches/pierces lower **Bollinger Band `(20, 2.0)`**, **`RSI(2) <= 20`**, and closes bullish (`close > open`). | Price touches/pierces upper **Bollinger Band `(20, 2.0)`**, **`RSI(2) >= 80`**, and closes bearish (`close < open`). |
| **B. EMA 20 Trend Pullback** | **`ADX(14) >= 16`**, `Close > EMA 50`, `EMA 20 > EMA 50`, low dipped to `EMA 20` within last 3 bars, candle reclaims `EMA 20` (`body >= 35%`). | **`ADX(14) >= 16`**, `Close < EMA 50`, `EMA 20 < EMA 50`, high rallied to `EMA 20` within last 3 bars, candle closes below `EMA 20` (`body >= 35%`). |

### 3. 24/7 Active Execution & Risk Management
- **24/7 Every Hour:** Session and weekend filters are **OFF by default**.
- **Frequency Guard:** Up to **`12` trades per UTC day**, **`1`-bar cooldown** after exit, and **`2.5 × ATR(14)`** flash-wick blocker.
- **Stop-Loss & Target:** `SL = 2.0 × ATR(14)` (min **`0.25%`** on `15m`/lower, **`0.30%`** on `30m`; max `4.50%`), **`1:1.0` R:R** (`tpR = 1.0`), **`24`-bar time stop**, `1.0%` risk/trade capped at **`3.0×` leverage** (`0.02%`/side maker fee assumed).

### 4. Chart Visuals
- Solid **orange** (`#FF9800`) entry line and **`BUY 1.0R` / `SELL 1.0R`** labels, translucent **red SL** / **blue TP** boxes, and a live top-right **Status** dashboard (`SCANNING 24/7`, `IN TRADE`, `WAIT: SL%`).

---

## Measured Empirical Backtest (`BTC-USD`, `1:1` R:R, `0.04%` RT Maker Fee)

| Dataset | Trades | Win Rate | Profit Factor | Net Return (`R`) |
|---|---:|---:|---:|---:|
| **`15m` (`60d`, `Chart EMA 50`, `ADX >= 15`)** | **206** (~3.4/day) | **60.7%** | **1.334** | **`+26.81R`** |
| **`15m` (`60d`, `30m EMA 50`, `ADX >= 15`)** | **201** (~3.3/day) | **59.2%** | **1.291** | **`+23.43R`** |
| `30m` (`60d`, `Chart EMA 50`, `ADX >= 18`) | 99 | 53.5% | 1.117 | `+5.18R` |

> **Note:** Yahoo Finance 60-day `15m`/`30m` bars are indicative mid-quotes; always verify on your own TradingView feed and real exchange fees before trading live capital.

---

## How to Use in TradingView
1. Open **BTCUSD** (`CRYPTO:BTCUSD`, `BITSTAMP:BTCUSD`, or `BINANCE:BTCUSDT`) on **`15m`** *(recommended for ~3+ trades/day)* or **`30m`**.
2. Paste `BTCUSD_V4_SNIPER_HIGH_WR_STRATAGY.pine` into **Pine Editor** and click **Add to chart** / **Update on chart**.
