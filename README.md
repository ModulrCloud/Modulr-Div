# Modulr Div

**Modulr Div** is an open-source TradingView indicator written in Pine Script v6 that detects RSI divergences, assigns each divergence a strength score, and adds EMA-based market context directly to the chart.

It is designed to make divergence signals easier to interpret without turning the chart into a wall of indicators.

> Part of the Modulr open-source trading tools project.

---

## Features

### RSI Divergence Detection

Modulr Div automatically detects:

- **Bullish RSI Divergence**
  - Price creates a lower low
  - RSI creates a higher low

- **Bearish RSI Divergence**
  - Price creates a higher high
  - RSI creates a lower high

Divergences are detected using confirmed price pivots.

---

## Divergence Strength Score

Not every divergence is equal.

Modulr Div calculates a **0–100 strength score** for each detected divergence using three components:

| Component | Weight |
|---|---:|
| RSI separation | 45% |
| Price separation relative to ATR | 35% |
| Pivot structure | 20% |

The result is displayed directly inside the divergence label.

Example:

```text
BULL DIV
72
```

A configurable **Strong Divergence Threshold** can be used to identify higher-scoring signals.

The default threshold is:

```text
65+
```

### How the score works

**RSI Separation**

Larger differences between the RSI values of the two pivots receive a higher score.

**Price Separation**

The price difference between pivots is normalized using ATR so that the scoring system can adapt to instruments with different prices and volatility.

**Pivot Structure**

The distance between the two pivots also contributes to the final score.

---

## EMA Market Context

Modulr Div includes two configurable exponential moving averages.

Default values:

- **Fast EMA:** 21
- **Slow EMA:** 200

The current trend displayed in the HUD is determined by their relationship:

```text
Fast EMA > Slow EMA = Bullish
Fast EMA < Slow EMA = Bearish
```

Optional EMA crossover labels can also be enabled.

---

## Chart HUD

An optional HUD displays information about the current visible chart area.

It includes:

- Number of visible candles
- Visible price range
- EMA trend
- Current RSI
- Strong divergence threshold
- Pivot confirmation delay

The HUD automatically updates as the visible chart area changes.

---

## Visible-Range Label Rendering

Modulr Div stores detected divergence events independently from their visual labels.

Labels are then reconstructed for the portion of the chart currently visible.

This allows the indicator to keep the chart relatively clean while still maintaining previously detected divergence information.

The visible chart range is used **only for rendering and HUD statistics**.

It is intentionally **not used for alert logic**, because TradingView alerts execute server-side and do not have a usable interactive chart viewport.

---

## Alerts

Modulr Div provides four TradingView alert conditions:

```text
MDiv Bullish Divergence
MDiv Bearish Divergence
MDiv Strong Bullish Divergence
MDiv Strong Bearish Divergence
```

Strong divergence alerts are triggered when the calculated strength is greater than or equal to the configured **Strong Divergence Threshold**.

### Important: Pivot Confirmation

Divergence detection uses confirmed pivots.

With the default:

```text
Pivot Bars Right = 5
```

a divergence occurring at a pivot cannot be confirmed until **5 candles later**.

The label is placed on the original pivot candle, while the alert occurs when that pivot becomes confirmed.

This is intentional and prevents an unconfirmed pivot from being treated as a completed divergence.

---

## Default Colors

Modulr Div uses the Modulr color system by default.

### Bullish

**Modulr Yellow**

```text
#FFB700
```

### Bearish

**Purple**

All primary colors can be changed from the TradingView indicator settings.

---

## Default Settings

| Setting | Default |
|---|---:|
| Fast EMA | 21 |
| Slow EMA | 200 |
| RSI Length | 14 |
| Pivot Bars Left | 5 |
| Pivot Bars Right | 5 |
| Minimum Pivot Distance | 5 |
| Maximum Pivot Distance | 60 |
| Strong Divergence Threshold | 65 |
| RSI Difference for Maximum Score | 15 |
| Price Difference for Maximum Score | 1.5 ATR |

These defaults are intended as general-purpose starting values and may not be appropriate for every market or timeframe.

---

## Installation

### TradingView

1. Open **TradingView**.
2. Open the **Pine Editor**.
3. Copy the contents of the Modulr Div Pine Script.
4. Paste it into the editor.
5. Select **Save**.
6. Select **Add to chart**.

You can then configure the indicator through the TradingView indicator settings.

---

## Creating Alerts

After adding Modulr Div to a chart:

1. Open TradingView's **Create Alert** dialog.
2. Select **Modulr Div** as the condition.
3. Choose the desired divergence alert.
4. Configure the notification method and alert frequency.
5. Create the alert.

For general divergence notifications, use:

```text
MDiv Bullish Divergence
MDiv Bearish Divergence
```

For signals filtered by the strength threshold, use:

```text
MDiv Strong Bullish Divergence
MDiv Strong Bearish Divergence
```

---

## Pine Script

Modulr Div currently targets:

```pine
//@version=6
```

The source code is intentionally available so that traders and developers can inspect the detection and scoring logic rather than relying on a closed-source signal system.

---

## Project Goals

Modulr Div is intended to explore a slightly different approach to technical indicators:

- Keep the underlying logic understandable
- Make signal strength visible instead of binary
- Provide useful context without excessive chart clutter
- Avoid relying on hidden or inaccessible calculations
- Keep the project open for experimentation and improvement

---

## Contributions

Issues, testing, ideas, and pull requests are welcome.

Some areas that may be explored in future versions include:

- Additional divergence types
- Alternative strength-scoring models
- Trend-aware divergence scoring
- Multi-timeframe analysis
- Additional alert filtering
- Performance improvements
- Expanded customization

If you discover an issue, please include:

- Symbol
- Timeframe
- Relevant indicator settings
- Screenshot when possible
- Description of the expected and actual behavior

---

## Disclaimer

Modulr Div is provided for **educational, research, and informational purposes only**.

It is not financial advice and should not be interpreted as a recommendation to buy, sell, or trade any asset.

Technical indicators can produce false signals. Historical performance does not guarantee future results. Always perform your own research and use appropriate risk management.

The authors and contributors are not responsible for trading losses or other financial decisions made using this software.

---

## License

See the repository's `LICENSE` file for licensing terms.

---

## Modulr

Modulr Div is part of the broader **Modulr** ecosystem and our experimentation with open, accessible financial and computational tools.

**Build openly. Understand the tools you use.**