# BTCUSD V4 Fast Pullback Strategy (`Pine Script v6`)

A **Pine Script v6** strategy (`BTCUSD_V4_SNIPER_HIGH_WR_STRATAGY.pine`) built for **BTCUSD** on **`15m`** (and **`30m` max**) — **24/7 active every hour**, with **no 4-hour filter** so trades fire frequently without waiting on slow 4H swings.

---

## How the Strategy Works

```text
  Trend Filter (Max TF = 30m: Chart EMA 50 + 3-bar Slope by default, or 30m EMA 50 / Off)
        │
        ├─── Bullish (Close > EMA 50 & EMA 50 rising)
        │       └── EMA20 Pullback (Default): ADX(14) >= 16 + EMA20 > EMA50 + Dip to EMA20 + Reclaim (Body >= 40%)
        │           [Optional: BB + RSI(2) <= 20 Sniper]
        │
        └─── Bearish (Close < EMA 50 & EMA 50 falling)
                └── EMA20 Pullback (Default): ADX(14) >= 16 + EMA20 < EMA50 + Rally to EMA20 + Reject (Body >= 40%)
                    [Optional: BB + RSI(2) >= 80 Sniper]
```

### 1. Fast Trend Filter (Max Timeframe = `30m`, No `4H`)
- Uses **`Chart EMA 50 (Fastest)`** with a **3-bar EMA 50 slope** (`ema50 > ema50[3]` for BUY, `ema50 < ema50[3]` for SELL) by default so flat/rolling-over chop is skipped, with options for **`30m EMA 50`** or **`Off (All Directions)`**.

### 2. Primary Entry Engine (`EMA20 Pullback Only` Default)
| Engine | BUY Condition | SELL Condition |
|---|---|---|
| **A. BB + RSI(2) Sniper** | Price touches/pierces lower **Bollinger Band `(20, 2.0)`**, **`RSI(2) <= 20`**, and closes bullish (`close > open`). | Price touches/pierces upper **Bollinger Band `(20, 2.0)`**, **`RSI(2) >= 80`**, and closes bearish (`close < open`). |
| **B. EMA 20 Trend Pullback** | **`ADX(14) >= 16`**, `Close > EMA 50`, `EMA 20 > EMA 50`, low dipped to `EMA 20` within last 3 bars, candle reclaims `EMA 20` (`body >= 40%`). | **`ADX(14) >= 16`**, `Close < EMA 50`, `EMA 20 < EMA 50`, high rallied to `EMA 20` within last 3 bars, candle closes below `EMA 20` (`body >= 40%`). |

### 3. 24/7 Active Execution & Risk Management
- **24/7 Every Hour:** Session and weekend filters are **OFF by default**.
- **Frequency Guard:** Up to **`12` trades per UTC day**, **`2`-bar cooldown** after exit, and **`2.5 × ATR(14)`** flash-wick blocker.
- **Stop-Loss & Target:** `SL = 2.7 × ATR(14)` (min **`0.25%`** on `15m`/lower, **`0.30%`** on `30m`; max `4.50%`), **`1:0.85` R:R** (`tpR = 0.85`, configurable to `1.0`), **`24`-bar time stop**, `1.0%` risk/trade capped at **`3.0×` leverage** (`0.02%`/side maker fee assumed).

### 4. Chart Visuals
- Solid **orange** (`#FF9800`) entry line and **`BUY 0.85R` / `SELL 0.85R`** labels, translucent **red SL** / **blue TP** boxes.
- **Outcome Dashed Lines & Labels:** Green (`#00E676`) dashed line + **`TP Hit`** on winning trades; Red (`#EF5350`) dashed line + **`SL Hit (Fail)`** or **`TP Not Hit (Fail)`** on losing trades.
- Live top-right **Status** dashboard (`SCANNING 24/7`, `IN TRADE`, `WAIT: SL%`).

---

## Measured Empirical Backtest (`BTC-USD`, `0.04%` RT Maker Fee)

| Dataset | Trades | Win Rate | Profit Factor | Net Return (`R`) |
|---|---:|---:|---:|---:|
| **`15m` (`60d`, `1:0.85`, `SL 2.7×ATR`, `Body >= 40%`)** | **169** (~2.8/day) | **66.3%** | **1.654** | **`+32.15R`** |
| `15m` (`60d`, `1:1.00`, `SL 2.7×ATR`, `Body >= 40%`) | 155 (~2.6/day) | 64.5% | 1.814 | `+35.72R` |

> **Note:** Yahoo Finance 60-day `15m`/`30m` bars are indicative mid-quotes; always verify on your own TradingView feed and real exchange fees before trading live capital.

---

## How to Use in TradingView
1. Open **BTCUSD** (`CRYPTO:BTCUSD`, `BITSTAMP:BTCUSD`, or `BINANCE:BTCUSDT`) on **`15m`** *(recommended for ~3+ trades/day)* or **`30m`**.
2. Paste `BTCUSD_V4_SNIPER_HIGH_WR_STRATAGY.pine` into **Pine Editor** and click **Add to chart** / **Update on chart**.
