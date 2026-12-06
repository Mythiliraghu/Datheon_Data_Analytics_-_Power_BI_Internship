# Financial Sample – Power BI Dashboard

## Project Overview
An interactive financial performance dashboard built using Microsoft Power BI and the Financial Sample dataset. The dashboard analyzes sales, profit, cost of goods sold (COGS), discounts, and business segment performance. It also includes a What-If scenario to explore the potential impact of reducing discounts.

## Dataset
- Source: Microsoft Financial Sample dataset
- Records: 700
- Columns: 16
- Key fields: Segment, Country, Product, Date, Sales, Gross Sales, Discounts, COGS, and Profit.

## Dashboard Pages

### 1. Financial Overview
- Total Sales, Total Profit, COGS, Gross Sales, and Discounts KPI cards.
- COGS Ratio, Gross Profit %, and Segment Margin.
- Quarterly Revenue Trend.
- Sales by Business Segment.

### 2. Profitability Analysis
- Profit by Business Segment.
- Profit Margin by Business Segment.
- Sales vs COGS by Segment.
- Profit Breakdown waterfall chart.

### 3. Scenario Analysis
- Interactive Discount Reduction % What-If parameter.
- Scenario Profit.
- Additional Profit from Scenario.
- Scenario Profit Improvement %.
- Actual vs Scenario Profit by Segment comparison chart.

## Key Financial Metrics
- Total Sales: 118.73M
- Total Profit: 16.89M
- Total COGS: 101.83M
- Gross Sales: 127.93M
- Discounts: 9.21M
- COGS Ratio: 85.77%
- Gross Profit Margin: 14.23%

## Scenario Analysis
A discount reduction scenario was implemented using a Power BI What-If parameter.

At an 8% discount reduction:
- Scenario Profit: 17.63M
- Additional Profit: 736.42K
- Scenario Profit Improvement: 4.36%

The scenario model allows users to adjust the discount reduction percentage and observe the resulting profit changes.

## Tools and Technologies
- Microsoft Power BI Desktop
- DAX
- Microsoft Excel
- Data visualization and financial analysis

## Deliverables
- `Financial_Sample_Dashboard.pbix` – Interactive Power BI dashboard.
- `Financial_Sample_Dashboard.pdf` – Exported dashboard report.
- `README.md` – Project documentation.

## Conclusion
This project demonstrates financial performance analysis, interactive dashboard development, DAX calculations, and What-If scenario modelling using Power BI.
