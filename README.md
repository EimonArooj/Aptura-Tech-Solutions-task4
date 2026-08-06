# 📈 End-to-End Business Intelligence & Predictive Analytics System
## Stock Trend Prediction using Linear Regression

## 📌 Project Overview

This project presents an **End-to-End Business Intelligence & Predictive Analytics System** designed to analyze historical stock market data and predict the next day's closing stock price using **Linear Regression**. The solution integrates **data preprocessing, exploratory data analysis (EDA), feature engineering, machine learning, and interactive business intelligence dashboards** to provide meaningful insights for financial analysis.

The project follows a complete analytics workflow—from raw data processing to predictive modeling and dashboard visualization—demonstrating how Business Intelligence and Machine Learning can work together to support data-driven decision-making.

---

## 🎯 Project Objectives

- Clean and preprocess historical stock market data.
- Perform exploratory data analysis to understand market behavior.
- Engineer meaningful features to improve prediction performance.
- Train a Linear Regression model for next-day stock price prediction.
- Evaluate model performance using regression metrics.
- Save the trained model for future predictions.
- Develop an interactive Power BI dashboard to visualize trends and business insights.

---

## 📂 Dataset Information

The dataset contains historical daily stock market records with the following attributes:

| Feature | Description |
|----------|-------------|
| Date | Trading Date |
| Open | Opening Price |
| High | Highest Price |
| Low | Lowest Price |
| Close | Closing Price |
| Volume | Number of Shares Traded |

---

## ⚙️ Project Workflow

```
Historical Stock Data
        │
        ▼
Data Preprocessing
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Engineering
        │
        ▼
Train-Test Split
        │
        ▼
Linear Regression Model
        │
        ▼
Model Evaluation
        │
        ▼
Prediction
        │
        ▼
Power BI Dashboard
```

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Loaded dataset using Pandas
- Checked missing values
- Removed unnecessary spaces from column names
- Converted Date column into datetime format
- Sorted data chronologically
- Converted price columns into numeric format
- Prepared clean dataset for analysis

---

## 📊 Exploratory Data Analysis (EDA)

The project includes multiple visualizations such as:

- Closing Price Trend
- Trading Volume Trend
- Correlation Heatmap
- Closing Price Distribution
- Boxplot Analysis

### Key Insights

- Stock prices fluctuate continuously over time.
- Trading volume varies significantly across trading days.
- Open, High, Low, and Close prices exhibit strong positive correlation.
- Outliers represent genuine market movements and were retained.

---

## ⚡ Feature Engineering

To improve predictive performance, several new features were created:

- MA_5 (5-Day Moving Average)
- MA_20 (20-Day Moving Average)
- Daily Return
- Momentum (5-Day)
- Volatility
- Moving Average Crossover

These engineered features capture market trends, momentum, and price volatility.

---

## 🤖 Machine Learning Model

### Algorithm Used

- Linear Regression

### Why Linear Regression?

- Simple and interpretable
- Fast training and prediction
- Effective baseline regression model
- Suitable for continuous value prediction

---

## 📈 Model Evaluation

The model was evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

An **Actual vs Predicted** comparison graph was also generated to assess prediction performance.

---

## 📊 Power BI Dashboard

An interactive dashboard was developed containing:

- Executive KPI Cards
- Closing Price Trend
- Trading Volume Analysis
- Monthly Stock Analysis
- Actual vs Predicted Price Comparison
- Interactive Date Filters

The dashboard enables users to explore stock market performance through intuitive visualizations.

---

## 🛠 Technologies Used

| Category | Tools |
|-----------|-------|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Visualization | Matplotlib |
| Model Storage | Joblib |
| Business Intelligence | Power BI |
| Development Environment | Jupyter Notebook |

---

## 📁 Project Structure

```
Stock-Trend-Prediction/
│
├── Dataset/
│   └── Stock_trend.csv
│
├── Notebook/
│   └── Stock_Trend_Prediction.ipynb
│
├── Models/
│   ├── stockTrend_LinearRegression.pkl
│   └── model_features.pkl
│
├── Dashboard/
│   └── Stock_Trend_Dashboard.pbix
│
├── Report/
│   └── Project_Report.pdf
│
├── Presentation/
│   └── Project_Presentation.pptx
│
├── README.md
└── requirements.txt
```

---

## 🚀 Future Improvements

- Integrate real-time stock market APIs
- Compare advanced machine learning models (Random Forest, XGBoost, LSTM)
- Deploy the solution using Streamlit or Flask
- Automate model retraining with new stock data
- Enhance dashboard with real-time analytics

---

## ⚠️ Limitations

- Predictions are based solely on historical stock prices.
- External factors such as market news and economic events are not considered.
- Linear Regression assumes linear relationships between variables.
- The model predicts only the next day's closing price.

---

## 📌 Conclusion

This project successfully demonstrates an end-to-end Business Intelligence and Predictive Analytics workflow by combining data preprocessing, feature engineering, machine learning, and interactive dashboard development. It highlights how historical stock data can be transformed into meaningful insights and predictive information to support better financial decision-making.

---

## 👨‍💻 Author

**EIMON AROOJ MAZHAR**

Data Science Intern

---

## ⭐ If you found this project useful, consider giving it a star!
