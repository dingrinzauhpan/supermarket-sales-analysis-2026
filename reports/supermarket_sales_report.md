# Supermarket Sales Analysis — 2026

## 1. Project Overview

### Background

This project analyzes a simulated supermarket sales dataset representing transactions across three branches in Myanmar: Yangon, Mandalay, and Naypyidaw.

The purpose of this project is to demonstrate practical data analysis skills using Python and to explore sales performance, profitability, customer characteristics, payment methods, monthly trends, and unusual transactions.

### Objectives

- Analyze overall sales and financial performance.
- Compare revenue and profitability across branches.
- Identify the best-performing product lines.
- Examine customer types and payment methods.
- Explore monthly revenue and transaction trends.
- Investigate high-value transactions and statistical outliers.
- Develop meaningful business insights from the analysis.

### Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## 2. Dataset Overview

### Dataset Information

| Attribute | Description |
|---|---|
| Dataset Name | Supermarket Sales 2026 |
| Total Transactions | 3,000 |
| Total Columns | 14 |
| Date Range | January 1 – December 21, 2026 |
| Currency | Myanmar Kyat (MMK) |
| Branches | Yangon, Mandalay, Naypyidaw |
| Data Format | CSV |

### Dataset Columns

| Column | Description |
|---|---|
| Invoice_ID | Unique transaction identifier |
| Date | Transaction date |
| Branch | Supermarket branch |
| Customer_Type | Member or Normal |
| Gender | Customer gender category |
| Product_Line | Product category |
| Unit_Price | Price per unit |
| Quantity | Number of units purchased |
| Discount | Discount amount |
| Total | Final sales amount after discount |
| Cost | Estimated transaction cost |
| Gross_Income | Gross profit from transaction |
| Payment | Payment method |
| Rating | Customer rating |

### Important Data Limitation

**This dataset is entirely simulated.** It was generated using Python with random values and a fixed random seed for reproducibility.

It does not represent actual supermarket transactions, real customer behavior, or verified Myanmar retail market statistics. The analysis is intended for educational purposes and portfolio demonstration.

## 3. Data Preparation and Validation

### Data Preparation

The dataset was generated and loaded using Python and Pandas.

The following preparation steps were performed:

1. Loaded the CSV dataset into a Pandas DataFrame.
2. Inspected the dataset structure and column data types.
3. Checked for missing values.
4. Checked for duplicate transaction records.
5. Verified unique invoice identifiers.
6. Validated sales and gross income calculations.
7. Examined negative or invalid financial values.

### Data Validation Results

| Validation Check | Result |
|---|---:|
| Total Records | 3,000 |
| Total Columns | 14 |
| Missing Values | 0 |
| Duplicate Invoices | 0 |
| Unique Invoices | 3,000 |
| Incorrect Sales Calculations | 0 |
| Incorrect Gross Income Calculations | 0 |
| Negative Sales Values | 0 |
| Negative Gross Income Values | 0 |

### Financial Calculation Logic

**Sales Revenue**

Total sales revenue represents the amount customers paid after discounts.

`Total = (Unit Price × Quantity) − Discount`

**Gross Profit**

`Gross Profit = Total − Cost`

**Gross Profit Margin**

`Gross Profit Margin = (Gross Profit / Revenue) × 100`

**Average Transaction Value**

`Average Transaction Value = Total Revenue / Number of Transactions`

All 3,000 transactions passed the financial calculation checks.

## 4. Overall Financial Performance

The supermarket dataset contains 3,000 transactions with the following financial results.

| Financial Metric | Value (MMK) |
|---|---:|
| Total Revenue | 1,188,816,077.74 |
| Total Cost | 869,608,484.17 |
| Gross Profit | 319,207,593.57 |
| Average Transaction Value | 396,272.03 |

**Gross Profit Margin: 26.85%**

### Key Findings

- Total revenue reached approximately 1.19 billion MMK.
- Total gross profit was approximately 319.21 million MMK.
- The overall gross profit margin was 26.85%.
- The average transaction value was approximately 396,272 MMK.

These figures describe the simulated dataset and should not be interpreted as actual supermarket financial performance.

## 5. Branch Performance Analysis

Branch performance was analyzed by comparing transaction volume, revenue, gross profit, and gross profit margin across the three supermarket branches.

### Branch Performance Summary

| Branch | Transactions | Revenue (MMK) | Gross Profit (MMK) | Margin |
|---|---:|---:|---:|---:|
| Mandalay | 1,030 | 415,786,900 | 111,073,700 | 26.71% |
| Yangon | 991 | 394,714,600 | 106,487,400 | 26.98% |
| Naypyidaw | 979 | 378,314,600 | 101,646,500 | 26.87% |

*Financial values are rounded for presentation.*

### Key Findings

- Mandalay recorded the highest transaction volume.
- Mandalay generated the highest revenue and gross profit.
- Yangon achieved the highest gross profit margin at 26.98%.
- Naypyidaw recorded the lowest revenue among the three branches.

### Visualizations

- `revenue_by_branch.png`
- `gross_profit_by_branch.png`
- `profit_margin_by_branch.png`

## 6. Product Line Performance Analysis

Product line performance was examined to identify which categories generated the most revenue and gross profit.

### Product Line Performance Summary

| Product Line | Transactions | Revenue (MMK) | Gross Profit (MMK) | Margin |
|---|---:|---:|---:|---:|
| Sports & Travel | 515 | 212,255,400 | 55,796,100 | 26.29% |
| Fashion | 505 | 201,541,100 | 54,489,900 | 27.04% |
| Food & Beverages | 523 | 201,459,900 | 54,952,400 | 27.28% |
| Home & Lifestyle | 490 | 200,399,800 | 53,172,800 | 26.53% |
| Electronics | 471 | 191,136,400 | 51,217,000 | 26.80% |
| Health & Beauty | 496 | 182,023,500 | 49,579,500 | 27.24% |

*Financial values are rounded for presentation.*

### Key Findings

- Sports & Travel generated the highest revenue and gross profit.
- Food & Beverages recorded the highest transaction count.
- Food & Beverages achieved the highest gross profit margin at 27.28%.
- Health & Beauty generated the lowest revenue.
- Sports & Travel had the lowest gross profit margin at 26.29%.

### Visualizations

- `revenue_by_product_line.png`
- `profit_margin_by_product_line.png`

### Interpretation

The product line with the highest revenue does not necessarily have the highest profit margin. Sports & Travel led in revenue, while Food & Beverages achieved a higher gross profit margin.

This demonstrates why revenue and profitability should be evaluated separately.

## 7. Customer Type Analysis

Customer transactions were grouped into Member and Normal categories to compare purchasing activity and profitability.

### Customer Performance Summary

| Customer Type | Transactions | Revenue (MMK) | Gross Profit (MMK) | Avg. Transaction (MMK) | Margin |
|---|---:|---:|---:|---:|---:|
| Member | 1,509 | 596,843,500 | 160,169,500 | 395,522.50 | 26.84% |
| Normal | 1,491 | 591,972,600 | 159,038,100 | 397,030.60 | 26.87% |

*Financial values are rounded for presentation.*

### Key Findings

- Member customers accounted for 1,509 transactions.
- Normal customers accounted for 1,491 transactions.
- Members generated slightly higher total revenue and gross profit.
- Normal customers had a slightly higher average transaction value.
- Gross profit margins were almost identical.

### Visualization

- `revenue_by_customer_type.png`

### Interpretation

The difference between Member and Normal customers was relatively small. The simulated dataset does not provide sufficient evidence to conclude that membership causes higher spending or profitability.

## 8. Payment Method Analysis

Payment methods were analyzed to compare transaction volume, revenue, gross profit, and average transaction value.

### Payment Performance Summary

| Payment Method | Transactions | Revenue (MMK) | Gross Profit (MMK) | Avg. Transaction (MMK) |
|---|---:|---:|---:|---:|
| Bank Transfer | 795 | 318,375,700 | 85,054,700 | 400,472.56 |
| KBZPay | 742 | 308,077,400 | 83,551,700 | 415,198.62 |
| Cash | 754 | 295,111,400 | 78,564,900 | 391,394.49 |
| WavePay | 709 | 267,251,600 | 72,036,300 | 376,941.56 |

*Financial values are rounded for presentation.*

### Key Findings

- Bank Transfer recorded the highest transaction count.
- Bank Transfer generated the highest total revenue and gross profit.
- KBZPay had the highest average transaction value.
- WavePay recorded the lowest revenue and average transaction value.

### Interpretation

Bank Transfer led in total revenue, while KBZPay led in average transaction value. These findings illustrate the difference between total payment volume and average spending per transaction.

### Data Limitation

Payment methods were randomly assigned during dataset generation. Therefore, these results do not establish actual payment preferences among Myanmar supermarket customers.

## 9. Monthly Sales Performance

Monthly sales performance was analyzed by comparing transaction volume, revenue, gross profit, and gross profit margin throughout the available dataset period.

### Monthly Performance Summary

| Month | Transactions | Revenue (MMK) | Gross Profit (MMK) | Margin |
|---|---:|---:|---:|---:|
| January | 243 | 99,476,210 | 26,514,538 | 26.65% |
| February | 225 | 88,529,290 | 24,555,031 | 27.74% |
| March | 277 | 111,196,800 | 29,679,865 | 26.69% |
| April | 247 | 92,766,520 | 25,212,066 | 27.18% |
| May | 237 | 96,020,980 | 26,305,713 | 27.40% |
| June | 236 | 99,632,170 | 27,145,546 | 27.25% |
| July | 303 | 112,419,700 | 29,441,298 | 26.19% |
| August | 268 | 110,291,500 | 29,808,691 | 27.03% |
| September | 249 | 99,318,290 | 26,575,290 | 26.76% |
| October | 291 | 116,994,900 | 30,826,409 | 26.35% |
| November | 240 | 92,392,420 | 24,730,887 | 26.77% |
| December | 184 | 69,777,380 | 18,412,260 | 26.39% |

*Financial values are rounded for presentation.*

### Key Findings

- October recorded the highest monthly revenue.
- December recorded the lowest revenue and transaction count.
- July had the highest transaction volume.
- February achieved the highest gross profit margin at 27.74%.
- August recorded the highest monthly gross profit.

### Important Observation

July had more transactions than October, but October generated higher revenue.

This demonstrates that transaction volume alone does not determine total revenue. Average transaction value also plays an important role.

### Visualization

- `monthly_revenue_trend.png`

### Data Limitation

The transaction dates were randomly assigned across the dataset period. Consequently, monthly differences should not be interpreted as genuine seasonal patterns or real-world consumer behavior.

**Data Coverage Note:** The dataset covers January 1 through December 21, 2026. Therefore, December represents only 21 days of data, rather than a complete month. Its revenue and transaction count should not be directly compared with those of full months. Additionally, transaction dates were randomly assigned in this simulated dataset, so the monthly results should not be interpreted as real seasonal sales patterns.

## 10. Gender Analysis

Sales performance was also grouped by the gender category recorded in the simulated dataset.

### Gender Performance Summary

| Gender | Transactions | Revenue (MMK) | Gross Profit (MMK) | Avg. Transaction (MMK) | Margin |
|---|---:|---:|---:|---:|---:|
| Female | 1,494 | 587,388,200 | 157,711,800 | 393,164.79 | 26.85% |
| Male | 1,506 | 601,427,900 | 161,495,800 | 399,354.50 | 26.85% |

*Financial values are rounded for presentation.*

### Key Findings

- Male transactions were slightly higher in number.
- Male customers generated slightly higher total revenue and gross profit.
- Female customers had a slightly lower average transaction value.
- Both categories had approximately the same gross profit margin.

### Visualization

- `revenue_by_gender.png`

### Interpretation

The differences between the two gender categories were relatively small. Since gender was randomly assigned, these results should not be used to make claims about actual purchasing behavior or gender-based spending patterns.

## 11. Correlation Analysis

Correlation analysis was performed to examine relationships between numerical variables in the dataset.

The following numerical columns were included:

- Unit_Price
- Quantity
- Discount
- Total
- Cost
- Gross_Income
- Rating

### Key Correlation Findings

| Variable Relationship | Correlation |
|---|---:|
| Total and Cost | 0.99 |
| Total and Gross Income | 0.93 |
| Cost and Gross Income | 0.87 |
| Unit Price and Total | 0.68 |
| Quantity and Total | 0.63 |
| Unit Price and Quantity | -0.01 |

### Key Findings

- Total and Cost had a very strong positive correlation.
- Total and Gross Income also showed a strong positive correlation.
- Unit Price and Quantity both had positive relationships with Total.
- Unit Price and Quantity were almost uncorrelated.
- Rating showed little relationship with the financial variables.

### Visualization

- `correlation_heatmap.png`

### Interpretation

The strong relationships between financial variables are partly explained by the formulas used to generate the dataset.

For example, gross income is calculated using sales revenue minus cost. Therefore, correlations between these variables should not be interpreted as independent business discoveries.

Correlation does not establish causation.

## 12. Transaction Value Distribution

Transaction values were examined using a histogram to understand how sales amounts were distributed.

### Statistical Summary

| Statistical Measure | Value (MMK) |
|---|---:|
| Mean | 396,272.03 |
| Median | 309,379.80 |
| Skewness | 0.96 |

### Key Findings

- The mean transaction value was higher than the median.
- The distribution showed positive (right) skewness.
- A smaller number of high-value transactions pulled the average upward.

### Visualization

- `transaction_distribution.png`

### Interpretation

The right-skewed distribution indicates that most transactions were concentrated at lower values, while a smaller number of transactions had substantially higher values.

This is why examining both the mean and median is useful when analyzing transaction data.

## 13. Outlier Detection Using the IQR Method

The Interquartile Range (IQR) method was used to identify unusually high or low transaction values.

### IQR Calculation

| Statistical Measure | Value (MMK) |
|---|---:|
| First Quartile (Q1) | 128,601.82 |
| Third Quartile (Q3) | 590,146.30 |
| Interquartile Range (IQR) | 461,544.48 |
| Lower Bound | -563,714.90 |
| Upper Bound | 1,282,463.02 |

The IQR method identifies potential outliers using values outside the lower and upper bounds.

### Outlier Detection Results

- Total transactions: 3,000
- Identified outliers: 38
- Normal transactions: 2,962
- Outlier percentage: 1.27%
- All identified outliers were on the upper side.
- No lower-side outliers were identified.

### Visualization

- `transaction_boxplot.png`

### Interpretation

The analysis identified 38 unusually high-value transactions. These transactions were flagged for further investigation rather than automatically removed.

An outlier is not necessarily an error. It may represent a legitimate high-value purchase.

## 14. Outlier Investigation

The 38 identified high-value transactions were investigated by branch and product line.

### Branch-Level Outlier Analysis

| Branch | Outlier Count | Total Revenue (MMK) | Average Transaction (MMK) |
|---|---:|---:|---:|
| Mandalay | 13 | 17,478,210.39 | 1,344,477.72 |
| Yangon | 13 | 17,698,777.17 | 1,361,444.40 |
| Naypyidaw | 12 | 16,379,184.77 | 1,364,932.06 |

### Product-Line Outlier Analysis

| Product Line | Outlier Count | Total Revenue (MMK) | Average Transaction (MMK) |
|---|---:|---:|---:|
| Electronics | 9 | 12,069,151.29 | 1,341,016.81 |
| Food & Beverages | 7 | 9,291,881.92 | 1,327,411.70 |
| Sports & Travel | 7 | 9,783,234.28 | 1,397,604.90 |
| Home & Lifestyle | 6 | 8,079,426.87 | 1,346,571.14 |
| Fashion | 5 | 6,831,528.06 | 1,366,305.61 |
| Health & Beauty | 4 | 5,500,949.92 | 1,375,237.48 |

### Key Findings

- Mandalay and Yangon had the highest outlier counts, with 13 each.
- Yangon generated the highest total revenue from outlier transactions.
- Naypyidaw had the highest average outlier transaction value.
- Electronics recorded the highest number of outliers.
- Sports & Travel had the highest average transaction value among product-line outliers.

### Outlier Revenue Contribution

| Transaction Group | Transactions | Revenue (MMK) | Revenue Share |
|---|---:|---:|---:|
| Normal Transactions | 2,962 | 1,137,259,905.40 | 95.66% |
| Outlier Transactions | 38 | 51,556,172.33 | 4.34% |

### Average Transaction Comparison

| Transaction Group | Average Value (MMK) |
|---|---:|
| Normal Transactions | 383,950.00 |
| Outlier Transactions | 1,356,741.38 |

The average outlier transaction was approximately 3.53 times higher than the average normal transaction.

### Visualization

- `normal_vs_outlier_average.png`

### Interpretation

Although outliers represented only 1.27% of transactions, they contributed 4.34% of total revenue.

These high-value transactions had a substantially higher average transaction value. However, the remaining 2,962 normal transactions generated the majority of total revenue.

Outliers were retained because they were valid records according to the dataset's generation and validation rules.

## 15. Key Business Insights

Based on the analysis of the simulated supermarket dataset, the following insights were identified:

### 1. Branch Performance

Mandalay generated the highest revenue and gross profit among the three branches, while Yangon achieved the highest gross profit margin.

### 2. Product Performance

Sports & Travel generated the highest revenue, while Food & Beverages achieved the highest gross profit margin.

### 3. Customer Performance

Member and Normal customers showed very similar revenue and profitability results.

### 4. Payment Methods

Bank Transfer generated the highest total revenue, while KBZPay had the highest average transaction value.

### 5. Monthly Performance

October recorded the highest monthly revenue, while July had the highest transaction volume.

### 6. Transaction Distribution

Transaction values were positively skewed, meaning a relatively small number of high-value transactions increased the overall average.

### 7. Outlier Analysis

Thirty-eight high-value transactions were identified using the IQR method. Although they represented only 1.27% of transactions, they contributed 4.34% of total revenue.

## 16. Business Recommendations

The following recommendations are illustrative ideas based on the patterns observed in this simulated dataset. They are not validated strategies for actual supermarket operations.

1. **Monitor Branch Performance:** Compare revenue and profit margins separately when evaluating branch performance.
2. **Evaluate Product Profitability:** Consider both sales volume and gross profit margin when reviewing product categories.
3. **Review Customer Segments:** Collect real customer data before making membership or customer-targeting decisions.
4. **Monitor Payment Performance:** Compare transaction volume and average transaction value when evaluating payment methods.
5. **Track Monthly Performance:** Use consistent monthly reporting to identify changes in sales and profitability.
6. **Investigate High-Value Transactions:** Review unusual transactions to distinguish legitimate large purchases from potential data errors.

## 17. Project Limitations

This project has several important limitations:

- The dataset is simulated and does not contain real supermarket transactions.
- Transaction dates and categorical values were randomly assigned.
- The dataset does not model actual customer purchasing behavior.
- Product categories do not represent verified real-world demand.
- Cost and gross profit were generated using simplified assumptions.
- The analysis does not include inventory, operating expenses, taxes, or other business costs.
- Gross profit should not be interpreted as net profit.
- Correlations and observed patterns cannot establish real-world causal relationships.

Therefore, the findings demonstrate analytical methods rather than actual Myanmar supermarket market conditions.

## 18. Conclusion

This project demonstrated an end-to-end exploratory data analysis workflow using Python.

A simulated dataset containing 3,000 supermarket transactions and 14 columns was generated, validated, analyzed, and visualized.

The analysis covered:

- Data preparation and validation.
- Financial performance analysis.
- Branch and product-line comparisons.
- Customer and payment analysis.
- Monthly sales trends.
- Gender-based comparisons.
- Correlation analysis.
- Transaction distribution analysis.
- Statistical outlier detection and investigation.

Through this project, practical experience was developed in using Pandas, NumPy, Matplotlib, and Seaborn to explore data, calculate business metrics, identify patterns, and communicate findings.

The project also demonstrates the importance of data quality, statistical reasoning, visualization, and understanding dataset limitations when conducting data analysis.

## 19. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |
| Git & GitHub | Version control and project publishing |

---

**Project:** Supermarket Sales Analysis — 2026

**Author:** Data Analysis Portfolio Project

**Dataset:** Simulated Myanmar Supermarket Transactions
