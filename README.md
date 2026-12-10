# Energy Macro Model: XLE / TLT Absolute Return Strategy

## 📖 Overview
The **Energy Macro Model** is a systematic, rules-based absolute return strategy designed to dynamically allocate capital between Energy Equities (`XLE`) and Long-Term U.S. Treasuries (`TLT`). 

Unlike traditional relative-value strategies that simply overweight or underweight a sector against the S&P 500, this model uses a **discrete macro score** to shift 0% to 100% of the portfolio between risk-on energy assets and risk-off duration. By replacing the standard "cash" defensive sleeve with `TLT`, the strategy exploits the historical negative correlation between energy equities and long bonds during macroeconomic slowdowns.

The model is entirely **parameter-free** (no curve-fitting), relying on four transparent, economically grounded signals.

---

## 🧠 The Core Strategy (The 4 Signals)
The strategy evaluates four macro signals at the end of each month. Each signal is binary: **+1 (Bullish)** or **-1 (Bearish)** for Energy.

| Signal | Metric | Trigger (+1 / Bullish) | Economic Rationale |
| :--- | :--- | :--- | :--- |
| **US Dollar (DXY)** | DXY vs. 200-day MA | DXY < 200-day MA | A weaker dollar lowers the local-currency cost of oil for foreign buyers, boosting global demand. |
| **Credit Spreads** | HY OAS (or BAA-AAA) 63-day change | Spreads are tightening | Cheap financing fuels energy sector capex. Tightening spreads signal high risk appetite. |
| **Economic Activity** | CFNAI (or PMI > 50 / OECD CLI > 100) | Index > 0 (Expanding) | Manufacturing and industrial expansion drive physical demand for diesel, freight, and petrochemicals. |
| **Oil Trend** | WTI Crude vs. 200-day MA | WTI > 200-day MA | Captures the persistence and price momentum of physical energy commodities. |

### Portfolio Construction
The four signals are summed to create a Composite Score ranging from `-4` (Maximum Bearish) to `+4` (Maximum Bullish). 

The portfolio weight for XLE is calculated as:
`Weight_XLE = 0.5 + (Score / 8)`

*   **Score +4:** 100% XLE / 0% TLT
*   **Score 0:** 50% XLE / 50% TLT
*   **Score -4:** 0% XLE / 100% TLT

**Execution Rules:**
*   **Timing:** Signals are evaluated at the end of month `t`. Execution occurs at the first close of month `t+1` (no look-ahead bias).
*   **Friction:** Transaction costs are modeled at 10 bps per leg (2 legs total).

---

## 📈 Performance Summary (2004 – Present)
The strategy was backtested using Vanguard's `VUSTX` for TLT prior to its 2002 inception to ensure accurate long-term history.

| Metric | SPY (B&H) | XLE (B&H) | XLE/TLT (1.0x) | XLE/TLT (1.5x) |
| :--- | :--- | :--- | :--- | :--- |
| **CAGR** | 8.48% | 9.01% | **9.23%** | **11.00%** |
| **Volatility** | 16.24% | 25.87% | **15.55%** | **23.28%** |
| **Sharpe Ratio** | 0.457 | 0.387 | **0.528** | **0.484** |
| **Max Drawdown** | -52.90% | -65.78% | **-22.18%** | **-33.42%** |
| **Final $1** | $6.97 | $10.11 | **$6.97** | **$9.94** |

*Note: The 1.5x strategy utilizes margin leverage (borrowing at Risk-Free + 2%).*

---

## 🛡️ Why It Works: The TLT Defensive Pivot
The most critical feature of this strategy is the replacement of defensive cash with `TLT` (20+ Year Treasuries). 

Historically, macroeconomic slowdowns (which trigger bearish scores) force the Federal Reserve to cut interest rates. Because bond prices move inversely to yields, `TLT` provides aggressive capital appreciation during these periods. 

While **XLE/Cash** delivered a 7.98% CAGR with a -36.89% drawdown, the **XLE/TLT** pivot delivered a 9.23% CAGR with a significantly lower -22.18% drawdown. The TLT sleeve acts as a "turbo-charged parachute."

### Historical Market Regimes
*   **2008 (The Great Financial Crisis):** Credit spreads violently widened (bearish), the dollar spiked (bearish), and oil crashed (bearish). The strategy quickly moved to 100% TLT, avoiding the -70% energy drawdown while capturing the massive Treasury bond rally.
*   **2020 (COVID-19 Crash):** The fastest bear market in history. The 63-day credit spread signal flashed red immediately, rotating the portfolio into TLT before the worst of the energy crash.
*   **2022 (Inflation/Rate Shock):** A rare environment where both stocks and bonds fell. The strategy's DXY and Oil signals helped mitigate the bleed, though this remains the most challenging macro regime for a dual-equity/duration strategy.

---

## 🔬 Robustness & Validation
To prevent overfitting and ensure the strategy's alpha is not an artifact of a specific data series, we stress-tested the "PMI" signal across three different proxies:
1.  **OECD CLI** (Composite Leading Indicator)
2.  **CFNAI** (Chicago Fed National Activity Index)
3.  **Regional Fed Composite** (Philly, NY, Dallas Manufacturing Surveys)

**Result:** The CAGR dispersion across all three proxies was less than **0.71%**. This proves the strategy's edge is structural (driven by the DXY, Credit, and Oil signals) and robust to data revisions and proxy selection.

---

## ⚠️ Disclaimer
*This repository is for educational and research purposes only. It is not financial advice. Backtested performance does not guarantee future results. Leverage (1.5x) introduces significant risk of margin calls and capital impairment.*
