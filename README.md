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

- **Technology** was the top-performing category, generating **$836K in sales** and **$145K in profit** — highest on both metrics.
- **Furniture** underperformed due to losses in Tables (-$17.7K) and Bookcases (-$3.5K), despite strong sales volume.
- **Discounts above 20%** on Tables consistently led to negative profit, with average profit dropping from **+$184 at 0% discount to -$239 at 50% discount**.
- **Texas** was the largest loss-making state (-$25.7K) despite generating $170K in revenue, indicating pricing or product mix issues.
- The business showed **consistent YoY growth** from 2015–2017, with revenue increasing from $470K to $733K.
- **Top 10% of customers contributed 30.6% of total revenue**, with a 98.5% repeat purchase rate.

## Recommendations

1. **Cap discounts on Tables and Bookcases at 20%** — beyond this threshold, every transaction is a net loss. Estimated annual profit recovery: ~$10K–15K.
2. **Investigate Texas operations** — high revenue but the deepest losses suggest regional pricing, shipping costs, or discount issues that need auditing.
3. **Double down on Technology** — highest margins across the board; prioritize marketing spend and inventory allocation here.
4. **Implement a loyalty program for top customers** — the top 10% are disproportionately valuable; proactive retention here protects ~31% of revenue.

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
