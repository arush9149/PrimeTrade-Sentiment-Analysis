# Bitcoin Market Sentiment vs Trader Performance Analysis

## 📌 Project Overview

This project analyzes the relationship between **Bitcoin Market Sentiment (Fear & Greed Index)** and **historical trader performance**.

The objective is to investigate whether market sentiment influences trading profitability and to uncover actionable insights from historical trading data.

---

## 📂 Dataset

### 1. Historical Trader Data
Contains information about:
- Account ID
- Coin
- Execution Price
- Trade Size
- Buy/Sell Side
- Long/Short Direction
- Closed PnL
- Fees
- Timestamp

### 2. Bitcoin Fear & Greed Index
Contains:
- Date
- Fear & Greed Value
- Market Classification
  - Extreme Fear
  - Fear
  - Neutral
  - Greed
  - Extreme Greed

---

## 🎯 Objective

- Merge trader data with daily market sentiment.
- Analyze trader performance under different market conditions.
- Discover patterns between market sentiment and profitability.
- Build a simple Linear Regression model to evaluate the relationship.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Analysis Performed

- Data Cleaning
- Data Integration
- Feature Engineering
- Exploratory Data Analysis
- Correlation Analysis
- Linear Regression
- Business Insights

---

## 📈 Key Findings

- Market sentiment showed only a weak positive relationship with trader profitability.
- The Linear Regression coefficient was positive (4.2297), suggesting slightly higher expected PnL as sentiment moves toward Greed.
- The R² score was approximately 0, indicating that market sentiment alone explains very little of the variation in trader profitability.
- Cryptocurrency trading performance depends on multiple factors beyond market sentiment.

---

## 🤖 Machine Learning

Model Used:

- Linear Regression

Evaluation Metrics:

- R² Score
- MAE
- RMSE

---

## 📁 Project Structure

```
PrimeTrade-Sentiment-Analysis/

│── data/
│     historical_data.csv
│     fear_greed_index.csv
│
│── notebook/
│     sentiment_analysis.ipynb
│
│── report/
│     report.pdf
│
│── images/
│
│── README.md
│── requirements.txt
```

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
```

Open:

```
sentiment_analysis.ipynb
```

Run all cells sequentially.

---

## 📌 Conclusion

The analysis indicates that Bitcoin market sentiment alone is not a strong predictor of trader profitability. Although a slight positive relationship exists between sentiment score and Closed PnL, trader performance is largely influenced by additional factors such as trading strategy, execution price, market volatility, trade size, and risk management.

Future work can improve predictive performance by incorporating additional market indicators and advanced machine learning models.