# 📊 Trader Behavior Insights – Web3 Trading Assignment

## 📝 Description
This project analyzes the relationship between trader behavior (profitability, volume, risk) and market sentiment (Fear vs Greed) using:

- **Historical Trader Data (Hyperliquid)**  
- **Bitcoin Fear/Greed Index**  

The goal is to uncover hidden trends that can inform smarter trading strategies.

---

## 📂 Folder Structure

- `notebook_1.ipynb` : Colab notebook containing full analysis  
- `csv_files/` : Input datasets  
  - `historical_data.csv` : Trader trade data  
  - `fear_greed_index.csv` : Market sentiment data  
- `outputs/` : Saved charts from analysis  
  - `avg_pnl_by_sentiment.png`  
  - `volume_by_sentiment.png`  
  - `avg_fee_by_sentiment.png`  
  - `win_rate_by_sentiment.png`  
  - `avg_position_size_by_sentiment.png`  
  - `daily_avg_pnl_by_sentiment.png`  
- `ds_report.pdf` : Summarized insights and findings  
- `README.md` : This file

---

## ⚙️ How to Run
1. Open `notebook_1.ipynb` in Google Colab  
2. Run all cells from top to bottom to reproduce analysis and charts  
3. Charts will automatically save in the `outputs/` folder

---

## 📈 Key Insights
- Traders tend to take **more risk and earn higher profitability during Greed phases**  
- Trading **volume and fees increase** during positive market sentiment  
- **Win-rate and position size** correlate with sentiment trends  
- Daily trends indicate **shifts in profitability often follow sentiment changes**

---

## 💡 Notes
- All analysis is done in Python (pandas, matplotlib)  
- Folder structure follows assignment submission guidelines  
- Charts are ready for direct reference in the report
