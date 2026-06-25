# E-Commerce Sales Analysis Dashboard

An end-to-end data analytics project that analyzes retail sales data using Python for data preprocessing and Power BI for interactive dashboard creation.

## Project Overview

This project explores sales performance across different regions, product categories, customer segments, and time periods. The goal is to uncover business insights and build an interactive dashboard that enables data-driven decision making.

## Tools & Technologies

- Python
- Pandas
- Jupyter Notebook
- Power BI
- Microsoft Excel / CSV

## Project Structure

```
E-COM/
├── dashboard/
│   └── analysis.pbix
├── data/
│   └── Superstore.csv
├── notebooks/
│   └── analysis.ipynb
├── images/
│   ├── overview.png
│   ├── product.png
│   ├── regional.png
│   └── time-trend.png
├── README.md
├── requirements.txt
└── .gitignore
```

## Workflow

1. Loaded the Superstore dataset.
2. Performed data cleaning and preprocessing using Pandas.
3. Conducted exploratory data analysis (EDA).
4. Imported the cleaned data into Power BI.
5. Designed an interactive dashboard with multiple report pages.

## Dashboard Pages

### 1. Executive Overview

- KPIs (Sales, Profit, Orders)
- Sales by Category
- Sales by Segment
- Top Performing Products
- Profit Distribution

![Overview](images/overview.png)

---

### 2. Product Analysis

- Category Performance
- Sub-Category Analysis
- Product-Level Insights
- Profitability Comparison

![Product Analysis](images/product.png)

---

### 3. Regional Analysis

- Sales by Region
- State-wise Performance
- Regional Profitability
- Geographic Insights

![Regional Analysis](images/regional.png)

---

### 4. Time Trend Analysis

- Monthly Sales Trend
- Monthly Profit Trend
- Year-over-Year Growth
- Seasonal Performance

![Time Trend](images/time-trend.png)

## Key Insights

- Technology generated the highest sales.
- Certain sub-categories achieved high sales but low profitability.
- Sales performance varied significantly across regions.
- Seasonal trends influenced revenue throughout the year.

## Dataset

Sample Superstore Dataset

## How to Run

### Python Analysis

```bash
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```

### Power BI Dashboard

Open:

```
dashboard/analysis.pbix
```

using Power BI Desktop.

## Author

Prem Sharma
