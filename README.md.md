# Retail Sales Performance Dashboard

## Project Overview
A beginner-level Business Intelligence project built in Microsoft Power BI to analyze a synthetic retail dataset of 600 transactions from January to December 2025.

## Tools
- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel

## Dashboard Pages
**Page 1 – Sales Overview**
- Total Sales, Total Profit, Total Orders and Profit Margin KPI cards
- Monthly Sales Trend
- Sales by Region

**Page 2 – Product Analysis**
- Sales and Profit by Category
- Top 10 Products by Sales
- Region, Category and Order Date slicers

## Key Metrics
| Metric | Result |
|---|---:|
| Total Sales | $406,805.45 |
| Total Profit | $129,132.95 |
| Total Orders | 600 |
| Profit Margin | 31.74% |

## DAX Measures
```dax
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Total Orders = DISTINCTCOUNT(Orders[Order ID])

Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
```

## Key Business Insights
1. **Monthly performance:** November 2025 had the highest sales ($46,991.05); October had the lowest ($15,561.55). Investigate demand, stock, promotions and other factors rather than assuming a cause.
2. **Regional performance:** Ontario led sales with $117,798.80, followed by Quebec ($101,584.70), West ($96,497.40) and Atlantic ($90,924.55).
3. **Category performance:** Technology led with $232,359.10 sales and $67,239.10 profit. Furniture generated $158,585.00 sales and $52,434.00 profit. Office Supplies generated $15,861.35 sales and $9,459.85 profit.
4. **Product performance:** Laptop was the top product by sales ($152,190.00), followed by Desk ($83,793.00) and Monitor ($60,957.00).
5. **Profitability:** Overall profit margin was 31.74%. Office Supplies has a relatively high margin despite lower revenue, so evaluate both revenue and profit before changing the product mix.

## Recommendations
- Investigate October's sales decline and November's recovery using promotion, inventory and customer data.
- Review the factors behind Ontario's leading sales performance.
- Monitor inventory and profitability for high-revenue products such as Laptop.
- Explore responsible cross-selling and bundling opportunities for Office Supplies.
- Track sales, profit and profit margin together.

## Data Limitation
This is a synthetic practice dataset, not actual company data. The analysis describes patterns in the sample and does not prove their causes. Validate recommendations with additional business information.

## Files to Include
- Power BI `.pbix` file
- Excel source dataset
- Screenshots of both report pages
- This README
- Business insights document
