# Sales-and-Profit-Dashboard
## Overview
This dashboard provides a comprehensive view of sales and profit performance across categories, years, states and customer segments. It is designed to help management, sales teams and analysts to quickly identify key trends, high-performing areas and opportunities for growth.

## Colunm Description
The dataset used contained the following key columns:
Order Date, Month, Year, Customer Name, State, Category, Sub-Category, Product Name, Sales, Quantity, Profit and Total Sales

 ## Key Business Questions 
•  Which product categories and subcategories generate the highest sales and profit and which ones are underperforming?

•  How are sales and profits trending over time (monthly and yearly) and what seasonal patterns or anomalies exist?

•  Who are the most profitable customers and how can the business reduce dependency on a few top customers while expanding the customer base?

•  Which states contribute the most to revenue and where does the business see opportunities to increase sales in low-performing states? 

•  Is profit growth aligned with sales growth or are high sales being reduced by low margins or high costs?

## Process
1. Data Cleaning & Preparation
 
•	Removed duplicates and ensured all sales/profit figures were numeric.

•	Checked for missing values in all colunms.

2. Column Derivations
   
•	Month and year columns were calculated using formula.

•	Total Sales: Calculated as Sales × Quantity for each transaction.

3. Pivot Tables & Aggregations

•	Total Sales & Profit: Summarized using pivot tables to calculate the overall revenue and profit.

•	Profit by Year and Category: Pivoted by Year and Category with summed profits.

•	Sales by Subcategory: Aggregated Sub-Category sales for product-level performance analysis.

•	Customer Count by Year: Counted distinct customers per year using pivot tables.

•	Sales by Month: Summed total sales for each month to observe seasonality.

•	Top 10 Customer Profits: Ranked customers by profit contribution.

•	Sales by State: Aggregated sales by state for geographic comparison.

4. Visualization (Excel Dashboards)
   
•	Used bar charts, line graphs, donut charts and maps for easy interpretation.

•	Applied conditional formatting and slicers (filters by Category, Year and Month).

•	Combined charts into a dashboard view for quick insights

## Dashboard
<img width="1281" height="589" alt="S P" src="https://github.com/user-attachments/assets/61076291-66c4-48a5-a1ee-b43279b5f240" />

## Insights
•  Overall sales reached $1.93M with a profit of $247K, but the profit margin is relatively low, suggesting high operating costs or discounts eroding profitability.

•  Profits peaked in 2023 at $39,774 with Technology consistently outperforming Furniture and Office Supplies, indicating Technology is the most profitable product line.

•  Phones and Chairs generated the highest sales while Labels, Envelopes and Art products contributed minimally this shows heavy reliance on a few strong subcategories.

•  Customer count grew steadily from 2021 to 2023 but dropped in 2024 suggesting that customer acquisition or retention efforts weakened in the most recent year.

•  Sales distribution varied widely across states with some underperforming which suggests untapped opportunities in low-sales areas.

•  The top customer, Tamara Chand generated almost $9,000 in profit showing profits are heavily concentrated among a few customers. This can create dependency risks.

•  Monthly sales peaked in November and December (≈ $234K–241K) but dropped significantly in February (≈ $60K) confirming strong seasonality in demand.

## Recommendations
•  Profit margins should be improved by reviewing pricing strategies, reducing operational inefficiencies and negotiating better supplier terms especially for Furniture and Office Supplies.

•  Management should expand and promote Technology products more aggressively since they consistently deliver the highest profit contribution across all years.

•  Low-performing subcategories like Labels and Envelopes should be discounted strategically to improve turnover without reducing margins.

•  Customer retention programs such as loyalty rewards and personalized offers should be implemented to reverse the decline in 2024 and sustain growth.

•  Underperforming states should be targeted with regional marketing campaigns and local partnerships to balance geographic sales distribution.

•  To reduce dependency on a small group of customers, mid-tier clients should be nurtured with targeted incentives, while new acquisition campaigns should broaden the customer base.

•  Seasonal sales dips especially in February and October should be addressed with aggressive promotions and peak seasons maximized with holiday bundles and campaigns.
