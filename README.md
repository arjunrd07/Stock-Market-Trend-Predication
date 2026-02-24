# Stock Market Trend Prediction System 📈

## 📌 Overview
This project is a Python tool that predicts stock market trends using **Moving Average Crossovers**. It fetches stock data, applies technical indicators (SMA/EMA), generates buy/sell signals, and backtests strategies with performance metrics.

---

## 🚀 Features
- **Data Fetching**: Get real-time and historical stock prices from Yahoo Finance (`yfinance`).  
- **Dual Strategy**: Supports both **Simple Moving Average (SMA)** and **Exponential Moving Average (EMA)** crossovers.  
- **Backtesting Metrics**: Calculates  
  - Total Return %  
  - CAGR (Compound Annual Growth Rate)  
  - Sharpe Ratio  
  - Max Drawdown  
  - Win Rate & Avg Trade Return  
- **Visuals**: Plots price charts with buy/sell markers and equity curves.  
- **Trade Logs**: Outputs a table of all trades for review.  

---

## 🛠️ Tech Stack
- **Language**: Python 3.8+  
- **Libraries**: Pandas, NumPy, Matplotlib, yfinance, pandas_datareader, tabulate  

---

## 📊 Strategy Logic
- **Golden Cross (Buy)**: Short-term MA crosses **above** long-term MA.  
- **Death Cross (Sell)**: Short-term MA crosses **below** long-term MA.  

---

## ⚡ Getting Started
### 1. Install Dependencies
```bash
pip install pandas numpy matplotlib yfinance tabulate pandas_datareader
```

### 2. Run Strategy
```python
from strategy import MovingAverageCrossStrategy_YF

MovingAverageCrossStrategy_YF("AAPL", short_window=50, long_window=200)
```

---

## 📄 Example Output
- Chart with price and crossover signals.  
- Equity curve showing portfolio growth.  
- Trade log with buy/sell events.  

---

