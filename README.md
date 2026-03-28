# Hyperliquid Trader Behavior × Bitcoin Fear & Greed Index
## Comprehensive Data Science Analysis Report

---

## Executive Summary

This analysis examines **211,224 trades** from **32 unique accounts** on Hyperliquid (May 2023 – May 2025), 
merged with the Bitcoin Fear & Greed Index to uncover how market sentiment drives trader performance.

| Metric | Value |
|--------|-------|
| Total Trades | 211,224 |
| Closed Trades (PnL ≠ 0) | 104,408 |
| Unique Traders | 32 |
| Unique Coins | 246 |
| Study Period | May 2023 – May 2025 |
| Overall Win Rate | **83.1%** |
| Total Realized PnL | **$10,254,487** |
| Best Trader (Net PnL) | **$2,136,334** |

---

## Key Findings

### 1. Sentiment vs Performance
| Sentiment | Avg PnL | Win Rate | Total Trades |
|-----------|---------|----------|--------------|
| Extreme Fear | $71.03 | 76.2% | 10,406 |
| Fear | **$112.63** | **87.3%** | 29,808 |
| Neutral | $71.20 | 82.4% | 18,159 |
| Greed | $85.40 | 76.9% | 25,176 |
| Extreme Greed | **$130.21** | **89.2%** | 20,853 |

### 2. Contrarian Long/Short Strategy
| Sentiment | Best Side | Avg PnL | Insight |
|-----------|-----------|---------|---------|
| Extreme Fear | SHORT | $50.26 | Markets still falling — shorts work |
| **Fear** | **LONG** | **$209.65** | Fear bottom → contrarian longs dominate |
| Neutral | LONG | $94.59 | Slight long bias |
| Greed | SHORT | $111.02 | Start fading the rally |
| **Extreme Greed** | **SHORT** | **$176.05** | Euphoria fade → shorts dominate |

### 3. Trader Segments
| Segment | Count | Avg Win Rate | Avg Total PnL |
|---------|-------|-------------|---------------|
| Top Performer | 5 | 79.3% | $1,151,000 |
| High Win Rate | 7 | 95.9% | $408,000 |
| Moderate | 14 | 85.8% | $131,000 |
| Underperformer | 6 | 68.5% | -$78,000 |

### 4. Temporal Insights
- **Best hour for avg PnL**: 12:00 IST ($243.82) — European market open overlap
- **Best hours for win rate**: 18:00 IST (92.8%) and 09:00 IST (92.7%)
- **Avoid**: 06:00 IST (74.7% WR) and 10:00 IST (73.0% WR)

### 5. Position Sizing
| Size Bucket | Avg PnL | Win Rate |
|-------------|---------|----------|
| Small (<$300) | $3.92 | 84.2% |
| Medium | $13.68 | 79.9% |
| Large | $43.13 | 84.8% |
| XL (>$7.6K) | **$333.75** | 83.9% |

**XL trades yield 85× higher avg PnL.** Size up when conviction is high.

### 6. Best Coins by Risk-Adjusted Returns
| Coin | Avg PnL | Win Rate | Total PnL |
|------|---------|----------|-----------|
| ENA | $654.61 | 93.4% | $217K |
| SUI | $223.15 | 94.0% | $199K |
| SOL | $325.96 | 83.9% | $1.64M |
| ETH | $252.48 | 76.8% | $1.32M |
| @107 | $162.18 | 81.7% | $2.78M |

---

## Strategic Recommendations

1. **Regime-Based Directional Bias**: Use FG < 40 as a LONG signal, FG > 75 as a SHORT signal
2. **Scale Position Size with Conviction**: XL positions significantly outperform — don't trade small when the signal is strong
3. **Optimal Trading Windows**: Focus activity around 12:00 IST and 18:00 IST
4. **Coin Focus**: ENA and SUI offer best win-rate-adjusted returns; @107 and SOL for highest volume
5. **Fee Management**: Keep fee ratio under 0.5% of gross PnL (top traders achieve <0.35%)
6. **Avoid Extreme Fear Entries**: Lowest win rate (76.2%) and low avg PnL — wait for stabilization

---

## Files Included
- `trader_sentiment_analysis.ipynb` — Full Jupyter notebook with all analysis & visualizations
- `fig1_dashboard.png` — Overview dashboard (9-panel)
- `fig2_behavioral.png` — Behavioral & temporal analysis (6-panel)
- `fig3_insights.png` — Strategic insights summary (5-panel)
- `README.md` — This report

---
*Analysis by: Dhyan | Dataset: Hyperliquid + Alternative.me Fear & Greed Index*
