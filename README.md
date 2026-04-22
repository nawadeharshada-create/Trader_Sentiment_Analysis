# Trader Performance vs Market Sentiment Analysis
**Primetrade.ai Data Science Intern Assignment**

## Overview
This project analyzes how Bitcoin market sentiment (Fear & Greed Index) impacts trader behavior and performance on the Hyperliquid exchange. 

## Project Setup & How to Run
1. Ensure you have Python installed along with `pandas`, `numpy`, `matplotlib`, and `seaborn`.
   *(You can install them via: `pip install pandas numpy matplotlib seaborn`)*
2. Clone or download this repository.
3. Ensure both datasets (`historical_data.csv` and `fear_greed_index.csv`) are in the same folder as the notebook.
4. Open `trader_sentiment_analysis.ipynb` in  VS Code.
5. Click "Run All" to execute the data pipeline, generate the metrics, and view the charts.

## Methodology
1. **Data Cleaning:** Loaded 211k+ historical trades and 2.6k+ days of sentiment data. Extracted dates from timestamps and resolved missing sentiment days using a forward-fill method.
2. **Metric Creation:** Grouped raw trades by `Account` and `Date` to calculate daily PnL, win rate, trade frequency, and long/short bias per trader.
3. **Segmentation:** Classified traders into behavioral archetypes, such as "Frequent vs Infrequent" traders based on median trade counts.

## Key Insights
1. **Extreme Greed lifts all boats:** Performance is consistently high across the board during Extreme Greed days.
2. **Fear is highly profitable for Frequent Traders:** Frequent traders thrive during Fear/Extreme Fear days, capitalizing on volatility.
3. **Greed causes Frequent Traders to underperform:** Overtrading during standard "Greed" days significantly hurts profitability compared to holding fewer, higher-quality setups.

## Strategy Recommendations
* **Rule 1 (Greed Markets):** Restrict daily trade frequency when sentiment enters "Greed." Shift to longer holding periods to prevent overtrading.
* **Rule 2 (Fear Markets):** Increase execution speed and frequency during "Fear" markets. Deploy scalping or high-frequency strategies to capture panic-induced volatility.
