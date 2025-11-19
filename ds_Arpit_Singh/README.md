# Data Science Assignment – Trader Behaviour & Bitcoin Sentiment Analysis

This project analyzes the relationship between cryptocurrency trader behavior and Bitcoin market sentiment (Fear & Greed Index). It includes robust data cleaning, timestamp parsing, dataset merging, feature engineering, visualizations, and aggregated statistical insights.

---

## 📁 Project Structure

ds_project/
│
├── notebook_1.ipynb # Main analysis notebook (cleaning, merging, plots)
├── ds_report.pdf # Final report for submission
│
├── csv_files/
│ ├── fear_greed_index_clean.csv
│ ├── historical_data_clean.csv
│ └── merged_trader_sentiment.csv
│
└── outputs/
├── sentiment_over_time.png
├── pnl_by_sentiment.png
├── long_short_ratio.png
├── correlation_heatmap.png
└── (any additional generated plots)


---

## 📊 Objectives

- Investigate how sentiment impacts trader behaviour.
- Visualize PnL distribution across market sentiment.
- Analyze trade directions (long vs short) under different emotional phases of the market.
- Build a clean merged dataset usable for modeling or forecasting.

---

## 🔧 Steps Performed

### **1. Data Cleaning**
- Standardized column names.
- Converted timestamps from:
  - UNIX milliseconds (scientific notation like `1.73E+12`)
  - IST datetime strings (`DD-MM-YYYY HH:MM`)
- Normalized sentiment labels.
- Created numerical sentiment score:  
  `extreme fear = -2 → extreme greed = +2`

### **2. Merging**
- Created a normalized `date` column from timestamps.
- Merged trader data with sentiment dataset on date.

### **3. Feature Engineering**
- Profitability flag (`1 = profit`, `0 = loss`)
- Notional exposure = `size_usd`
- Leverage bucket (low/medium/high/very-high)
- Trade direction cleanup (long/short)

### **4. Visualizations**
All plots stored inside `/outputs/`:
- Sentiment timeline
- Profit & loss by sentiment
- Long vs short ratio
- Correlation heatmap

### **5. Aggregated Insights**
Generated summary statistics:
- Average PnL
- Median PnL
- Win rate
- Average notional
- Trade frequency per sentiment state

---

## 📈 Key Findings

- Traders increase exposure in “greed” phases but profitability does not always follow.
- Fear phases lead to more cautious trading and more stable PnL.
- Sentiment correlates weakly with profitability but strongly with risk-taking behaviour.
- Sentiment is a **risk-management** tool rather than a **price prediction** tool.

---

## ▶ How to Run the Project

1. Upload both files:
   - `fear_greed_index.csv`
   - `historical_data.csv`

2. Open `notebook_1.ipynb` in **Google Colab** or Jupyter.

3. Run all cells in order.

4. Processed datasets and plots will be automatically saved in:
   - `/csv_files/`
   - `/outputs/`

---

## 📄 Report
The final submission-ready PDF is included as:

👉 `ds_report.pdf`

This contains:
- Summary of workflow
- Key insights
- Data cleaning methodology
- Findings and conclusions

---

## 🤝 Contribution
Feel free to fork this repository, suggest improvements, or build additional modeling layers on the cleaned dataset.

---

## 📬 Contact
For questions or improvements, connect via GitHub or email.
