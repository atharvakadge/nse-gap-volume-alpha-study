# NSE Overnight Gap & Relative Volume Regime Study (NIFTY-100)

An event-driven quantitative research pipeline analyzing 5 years of daily price and volume data across ~90 liquid NSE equities to test post-gap momentum versus mean-reversion hypotheses under realistic Indian market execution constraints.

![Equity Curve and Drawdown Tearsheet](institutional_gap_tearsheet.png)

---

## 1. Research Hypothesis
Overnight gaps ($\ge 2.5\%$) in Indian large-cap equities behave differently depending on institutional participation:
* **High Relative Volume (`RVOL >= 2.0x`):** Driven by major news/earnings, leading to intraday price exhaustion and flat post-close returns.
* **Low Relative Volume (`RVOL < 1.2x`):** Driven by gradual accumulation or temporary liquidity air pockets, exhibiting multi-day drift (for gap-ups) or mean reversion (for gap-downs).

---

## 2. Methodology & Bias Controls
* **Universe:** ~90 liquid NSE NIFTY-100 constituents over a 5-year lookback window (~2,020 total gap events).
* **Look-Ahead Bias Prevention:** Signals are evaluated at market close (`3:30 PM IST`) and entered close-to-close, ensuring full-day `RVOL` (`Volume / 20D SMA Volume`) is strictly known prior to execution.
* **Indian Transaction Costs:** Deducted **10 bps (0.10%)** round-trip per trade to account for STT, stamp duty, exchange fees, and slippage.
* **Portfolio & Out-of-Sample Stress Testing:** Aggregated simultaneous same-day signals into equal-weighted daily baskets (`groupby(date).mean()`) and split the timeline into **In-Sample (`< 2025`)** and **Out-of-Sample (`>= 2025`)** regimes.

---

## 3. Summary of Findings (3-Day Holding Horizon)

| Strategy Regime | Events ($n$) | Active Days | Avg Net Return | Win Rate | Basket Sharpe | Max Drawdown | $t$-stat ($p$-value) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Low-RVOL Gap-Up Drift (`< 1.2x`)** | 337 | 70 | **+0.884%** | 63.2% | +0.44 | -19.0% | +3.72 ($p = 0.0002$) |
| **Low-RVOL Gap-Down Reversion (`< 1.2x`)** | 378 | 83 | **+0.805%** | 56.9% | -0.70 | -44.7% | +3.75 ($p = 0.0002$) |
| **High-RVOL Gap-Up Control (`>= 2.0x`)** | 420 | 272 | +0.053% | 55.2% | -0.28 | -76.2% | +0.19 ($p = 0.8463$) |

### Key Takeaways & Limitations
1. **Volume Filters Matter:** High-volume gap-ups show no statistically significant edge ($p = 0.85$), confirming that buying high-volume breakouts at the close suffers from intraday exhaustion.
2. **Event-Level Alpha vs. Portfolio Tail Risk:** While low-volume gap-downs show a positive event-level mean (+0.805%, $t = 3.75$), compounding equal-weighted daily baskets exposes the book to severe tail drawdowns (-44.7%) during broad macro selloffs when 20+ stocks gap simultaneously.
3. **Next Steps:** Introduce a NIFTY 200-DMA trend filter and index beta hedging to isolate stock-specific gap alpha from market-wide shock days.

---

## 4. Tech Stack & How to Run
* **Libraries:** `Python`, `pandas`, `numpy`, `scipy`, `matplotlib`, `yfinance`
* Open [`nse_gap_regime_analysis.ipynb`](nse_gap_regime_analysis.ipynb) directly in Google Colab or Jupyter Notebook and run all cells.
