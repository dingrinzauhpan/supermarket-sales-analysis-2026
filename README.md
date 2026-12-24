# Supermarket Sales Analysis — 2026

## Project Overview

This project analyzes a simulated supermarket sales dataset representing transactions across three branches in Myanmar during 2026.

The analysis uses Python to explore sales performance, profitability, customer segments, payment methods, monthly trends, and unusual high-value transactions.

The goal is to demonstrate practical data analysis skills, from data validation and exploratory analysis to business insights and recommendations.

**Important:** This dataset is synthetically generated for educational and portfolio purposes. It does not represent actual supermarket transactions or real Myanmar market statistics.

## Project Objectives

- Evaluate overall sales and profitability.
- Compare performance across branches.
- Analyze product line performance.
- Examine customer types and gender distributions.
- Compare payment methods.
- Explore monthly sales trends.
- Investigate transaction value distributions.
- Detect and analyze high-value outliers.
- Translate findings into business recommendations.

## Dataset Overview

| Attribute | Description |
|---|---|
| Records | 3,000 transactions |
| Time Period | January 1 – December 21, 2026 |
| Branches | Yangon, Mandalay, Naypyidaw |
| Product Lines | 6 |
| Customer Types | Member, Normal |
| Payment Methods | 4 |
| Currency | MMK |
| Columns | 14 |

### Dataset Columns

`Invoice_ID`, `Date`, `Branch`, `Customer_Type`, `Gender`, `Product_Line`, `Unit_Price`, `Quantity`, `Discount`, `Total`, `Cost`, `Gross_Income`, `Payment`, `Rating`.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Results

| Metric | Result |
|---|---:|
| Total Revenue | 1,188,816,077.74 MMK |
| Total Cost | 869,608,484.17 MMK |
| Gross Profit | 319,207,593.57 MMK |
| Gross Profit Margin | 26.85% |
| Average Transaction Value | 396,272.03 MMK |
| Total Transactions | 3,000 |

## Key Findings

- **Branch Performance:** Mandalay recorded the highest revenue and gross profit among the three branches.
- **Product Performance:** Sports & Travel generated the highest revenue, while Food & Beverages had the highest transaction count.
- **Payment Methods:** Bank Transfer generated the highest total revenue. KBZPay had the highest average transaction value.
- **Customer Segments:** Member and Normal customers showed very similar financial performance.
- **Monthly Performance:** October recorded the highest revenue, while July had the highest transaction count.
- **Transaction Distribution:** Transaction values were right-skewed, with the mean exceeding the median.
- **Outlier Analysis:** The IQR method identified 38 high-value transactions, representing 1.27% of all transactions and 4.34% of total revenue.

## Visualizations

All charts are available in the `visualizations/` directory.

### Revenue by Branch
![Revenue by Branch](visualizations/revenue_by_branch.png)

### Revenue by Product Line
![Revenue by Product Line](visualizations/revenue_by_product_line.png)

### Monthly Revenue Trend
![Monthly Revenue Trend](visualizations/monthly_revenue_trend.png)

### Transaction Value Distribution
![Transaction Distribution](visualizations/transaction_distribution.png)

### Transaction Boxplot
![Transaction Boxplot](visualizations/transaction_boxplot.png)

### Correlation Heatmap
![Correlation Heatmap](visualizations/correlation_heatmap.png)

### Additional Visualizations

Other charts include:
- Gross profit by branch
- Profit margin by branch
- Profit margin by product line
- Revenue by customer type
- Revenue by gender
- Normal versus outlier average transaction value

## Methodology

1. Dataset generation and loading.
2. Data inspection and validation.
3. Data cleaning and preparation.
4. Exploratory Data Analysis (EDA).
5. Financial performance analysis.
6. Categorical and monthly analysis.
7. Correlation analysis.
8. Transaction distribution analysis.
9. Outlier detection using the Interquartile Range (IQR) method.
10. Business insights and recommendations.

## Project Structure

```text
Project03_Supermarket_Sales_Analysis/
├── data/
│   └── supermarket_sales_2026.csv
├── notebooks/
│   └── supermarket_sales_analysis.ipynb
├── reports/
│   └── supermarket_sales_report.md
├── visualizations/
│   ├── correlation_heatmap.png
│   ├── gross_profit_by_branch.png
│   ├── monthly_revenue_trend.png
│   ├── normal_vs_outlier_average.png
│   ├── profit_margin_by_branch.png
│   ├── profit_margin_by_product_line.png
│   ├── revenue_by_branch.png
│   ├── revenue_by_customer_type.png
│   ├── revenue_by_gender.png
│   ├── revenue_by_product_line.png
│   ├── transaction_boxplot.png
│   └── transaction_distribution.png
└── README.md
```

## How to Run

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Open the project directory:

   ```bash
   cd Project03_Supermarket_Sales_Analysis
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/supermarket_sales_analysis.ipynb` and run the cells.

## Limitations

- The dataset is simulated and does not represent actual business records.
- Several categorical variables were randomly assigned.
- Monthly transaction dates were randomly assigned, so the data does not model actual seasonal demand.
- December contains data only through December 21, 2026.
- Correlation does not imply causation.
- Outliers were investigated but not automatically removed.

## Detailed Report

See [`reports/supermarket_sales_report.md`](reports/supermarket_sales_report.md) for the complete analysis, findings, and business recommendations.

## Author

**Data Analysis Portfolio Project**

Created using Python, Pandas, Matplotlib, Seaborn, and Jupyter Notebook.