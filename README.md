# 📊 Nasdaq 100 Risk & Performance Power BI Dashboard

## 📁 Project Overview
This Power BI project analyzes the **Nasdaq 100 stock market data** using key financial metrics like Open, High, Low, and Close prices.  
The dashboard evaluates **market performance, volatility, and trend behavior** to help investors and analysts make data-driven decisions.

---

## 🚀 Key Objectives
- Analyze Nasdaq 100 price movement trends.
- Measure **returns, risk, and volatility**.
- Create **interactive dashboards** to visualize performance insights.
- Apply **technical analysis** using Moving Averages and Sharpe Ratios.

---

## 🧮 Dataset Description
| Column | Description |
|--------|-------------|
| `Date` | Trading date of the stock data |
| `Open` | Opening price |
| `High` | Highest price of the day |
| `Low` | Lowest price of the day |
| `Close` | Closing price |
| `Volume` *(optional)* | Total traded volume (if available) |

You can also extract:
- `Month` and `Year` from the Date column for trend analysis.

---

## ⚙️ Data Preparation Steps
1. Load the Excel file **Nasdaq 100.xlsx** into Power BI.
2. Clean and format data using Power Query.
3. Extract:
   - Month (`=FORMAT([Date],"MMM")`)
   - Year (`=YEAR([Date])`)
4. Create relationships (if needed for multi-timeframe analysis).
5. Add all **DAX measures** from the provided `Nasdaq100_Measures.txt`.

---

## 📈 Created Measures

Here’s a summary of important measures created:

| Measure | Description |
|----------|--------------|
| **Average Close Price** | Mean of close prices |
| **Average Return** | Average daily % return |
| **Growth %** | Overall growth between start & end date |
| **Cumulative Close** | Running total of close prices |
| **Volatility Index** | Measures fluctuation in closing price |
| **Positive Day %** | % of days with positive returns |
| **Sharpe Ratio** | Risk-adjusted performance |
| **50 Day MA / 200 Day MA** | Short-term & long-term moving averages |
| **Total Trading Days** | Total number of records |
| **Avg Volatility** | Average volatility of returns |

---

## 🎨 Dashboards Overview

### 🧭 Dashboard 1: **Market Overview**
**Visuals:**
- KPI Cards → Avg Close, Growth %, Total Trading Days  
- Line Chart → Close Price over Time  
- Donut Chart → Monthly Distribution of Trading Days  
- Slicer → Month, Year  

---

### 📉 Dashboard 2: **Risk & Performance**
**Visuals:**
- Line Chart → Volatility Index & Average Close  
- Bar Chart → Average Return by Month  
- KPI Cards → Sharpe Ratio, Positive Day %, Max Volatility  
- Pie Chart → Positive vs Negative Days  
- Slicer → Year  

---

### 📊 Dashboard 3: **Trend Analysis**
**Visuals:**
- Line Chart → 50-day vs 200-day Moving Averages  
- Area Chart → Cumulative Close over Time  
- Card → Average Return  
- Combo Chart → Close Price with Moving Averages  

---

## 💡 Insights Derived
- Identified **most profitable months and years** using slicers.
- Found correlation between **volatility and growth**.
- Detected **bullish/bearish trends** using 50-day & 200-day MAs.
- Measured **market risk-adjusted performance** via Sharpe Ratio.

---

## 🧠 Tools Used
- **Microsoft Power BI**
- **Excel (Nasdaq 100 Dataset)**
- **DAX (Data Analysis Expressions)** for custom calculations

---

## 📎 Files Included
- `Nasdaq 100.xlsx` → Raw dataset  
- `Nasdaq100_Measures.txt` → All DAX measures  
- `README.md` → Project documentation  

---

## 🏁 Final Note
This project demonstrates **data modeling, DAX expertise, and dashboard storytelling** in Power BI.  
It’s ideal for showcasing **financial analysis and visualization** skills in your portfolio.

---

### 🙏 Thank You
If you like this project, please ⭐ the repository and connect with me:

- **GitHub:** [https://github.com/adityabet](https://github.com/adityabet)  
- **LinkedIn:** [https://linkedin.com/in/aditya-bet-592372219](https://linkedin.com/in/aditya-bet-592372219)  
- **Email:** [adityabet214@gmail.com](mailto:adityabet214@gmail.com)
