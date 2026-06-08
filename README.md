# Bitcoin Market Sentiment & Trader Performance Analysis

> **Internship Assignment** — Exploring the relationship between Fear/Greed sentiment and Hyperliquid trader performance.

---

## 📁 Project Structure

```
bitcoin_sentiment_analysis/
├── analysis.py              # Main analysis script (all charts)
├── notebook.ipynb           # Full Jupyter notebook with narrative
├── README.md                # This file
└── charts/
    ├── dashboard.png        # Core 6-panel dashboard
    ├── temporal_analysis.png
    └── trader_analysis.png
```

---

## 📊 Datasets

| Dataset | Rows | Key Columns |
|---|---|---|
| `fear_greed_index.csv` | 2,644 | date, value, classification |
| `historical_data.csv` | 211,224 | Account, Coin, Side, Closed PnL, Timestamp IST, Direction, Size USD |

**Data range:** Feb 2018 – May 2025 (sentiment) | Nov 2024 – May 2025 (trades)

---

## 🔑 Key Findings

### 1. Fear = Higher Average PnL
Traders during **Fear** and **Extreme Fear** periods earn higher average PnL per trade:

| Sentiment | Avg PnL/Trade | Win Rate | Long/Short Ratio |
|---|---|---|---|
| Extreme Fear | $71 | 76.2% | **2.21** |
| Fear | **$113** | 87.3% | 1.64 |
| Neutral | $71 | 82.4% | 1.61 |
| Greed | $85 | 76.9% | 0.73 |
| Extreme Greed | $130 | **89.2%** | 0.82 |

> **Insight:** Traders are contrarian — they go long heavily during fear and short during greed, matching classic "buy the fear" wisdom.

### 2. Extreme Greed Has Best Risk/Reward (But for a Surprising Reason)
- Extreme Greed: **11.0x** R/R ratio — driven by very small average losses ($13), not large wins
- Extreme Fear: 2.2x R/R — largest average losses ($61) but also large average gains ($132)

> This suggests traders are more disciplined with stop-losses during bull euphoria, while Fear periods attract higher-stakes bets.

### 3. Traders Go Long During Fear, Short During Greed
- **Fear/Extreme Fear**: Long/Short ratio of 1.6–2.2 (strong long bias)
- **Greed/Extreme Greed**: Long/Short ratio of 0.73–0.82 (short bias)

This is classic contrarian behavior — traders bet against the crowd.

### 4. Volume Spikes During Fear
- Fear: **$483M** total volume (48% of all volume)
- Extreme Greed: only $124M

High volatility during fear = higher activity, larger position sizes.

### 5. Top Coin Preferences Shift With Sentiment
| Sentiment | #1 Coin | #2 Coin | #3 Coin |
|---|---|---|---|
| Extreme Fear | HYPE | ETH | SOL |
| Fear | HYPE | SOL | ETH |
| Neutral | SOL | HYPE | @107 |
| Greed | @107 | SOL | ETH |
| Extreme Greed | @107 | HYPE | BTC |

> **@107** (an index/perp token) dominates during greed phases — traders seek high-beta exposure in bull markets.

### 6. Short Trades Are More Profitable During Fear
| Sentiment | Avg Long PnL | Avg Short PnL |
|---|---|---|
| Extreme Fear | $81 | **$123** |
| Fear | $83 | **$208** |
| Greed | **$89** | $55 |
| Extreme Greed | **$62** | $29 |

> Shorting during fear (counter-intuitive) is highly profitable — likely catching dead-cat bounces.

---

## 🧠 Trading Strategy Recommendations

1. **Go Long on Extreme Fear days** — highest long/short ratio (2.2x) with good win rates (76%)
2. **Reduce risk during Greed** — R/R deteriorates; losses are smaller but so are wins
3. **Trade HYPE and SOL during Fear** — these dominate profitable trades
4. **Expect higher volatility + volume during Fear** — size positions accordingly
5. **Track top wallets** — Trader 1 (`0xb123...`) made **$2.1M** across 6,279 trades with 79% win rate; mirroring such wallets is viable

---

## 🚀 Setup & Run

```bash
pip install pandas numpy matplotlib seaborn jupyter

# Run charts
python3 analysis.py

# Open notebook
jupyter notebook notebook.ipynb<img width="2436" height="1981" alt="dashboard" src="https://github.com/user-attachments/assets/c45591ad-1a70-4c51-82fb-696c4f74d806" />

```

---

## 📈 Charts

### Dashboard
<img width="1280" height="1041" alt="image" src="https://github.com/user-attachments/assets/ff1fcad4-ea36-4644-942a-7501fedbc9d8" />


### Temporal Analysis
<img width="2685" height="889" alt="image" src="https://github.com/user-attachments/assets/f09e6855-f514-47ba-bb53-361dd291dd7a" />


### Trader Analysis
<img width="2385" height="887" alt="image" src="https://github.com/user-attachments/assets/43335ff9-9907-4510-bcc1-3dcbb663d925" />


---

*Analysis by candidate for internship selection process.*
