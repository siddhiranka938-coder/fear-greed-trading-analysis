# 📈 Trader Behavior Analysis Using Fear & Greed Index

## Project Overview

This project analyzes historical trader performance together with the Fear & Greed Index to understand how market sentiment influences trading behavior and profitability.

The project includes data preprocessing, exploratory data analysis (EDA), trader segmentation, visualizations, and strategy recommendations.

---

## Objectives

- Clean and preprocess trading and sentiment datasets
- Merge both datasets using trading date
- Analyze trader performance across different market sentiments
- Compare Fear vs Greed market conditions
- Segment traders based on trading behavior
- Generate actionable insights and strategy recommendations

---

## Dataset

### 1. Historical Trader Data
Contains:
- Account
- Coin
- Execution Price
- Trade Size
- Closed PnL
- Direction
- Timestamp

### 2. Fear & Greed Index
Contains:
- Date
- Fear & Greed Value
- Market Sentiment Classification

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Analysis Performed

- Data Cleaning
- Missing Value Analysis
- Duplicate Detection
- Date Conversion
- Dataset Merging
- Daily PnL Analysis
- Win Rate Analysis
- Trade Frequency Analysis
- Position Size Analysis
- Long vs Short Analysis
- Trader Segmentation
- Strategy Recommendations

---

## Visualizations

- Average PnL by Market Sentiment
- Win Rate Comparison
- Trade Frequency Analysis
- Long vs Short Distribution
- PnL Distribution (Box Plot)

---

## Key Insights

- Compared trader profitability during Fear and Greed market conditions.
- Analyzed how market sentiment affects trading behavior.
- Identified trader segments based on consistency and trading activity.
- Proposed strategy recommendations using data-driven insights.

---

## Project Structure

```
├── data/
│   ├── historical_data.csv
│   ├── fear_greed_index.csv
│
├── notebook/
│   └── Trader_Analysis.ipynb
│
├── images/
│   ├── avg_pnl.png
│   ├── win_rate.png
│   ├── trade_frequency.png
│
├── README.md
├── requirements.txt
```

---

## Future Improvements

- Machine Learning model for profitability prediction
- Interactive Streamlit dashboard
- Advanced trader clustering
- Real-time sentiment integration

---

## Author

**Khushi Ranka**

B.Tech CSE | Data Analytics | Python | Machine Learning
