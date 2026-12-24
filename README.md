# amazon india sales dashboard

by rishab | excel + python eda (sapphire iq)

## 1. what this is
built for manoj to share with ravi (non-tech manager). quick view of amazon india sales, profit, categories, orders, returns/cancels, payments, fulfillment, and states.

## 2. dataset
- 10,000 rows, 13 cols, dates 2024–2026
- raw file: `data/raw/Amazon Sales Data India.xlsx` (left untouched)
- cleaned copy: `data/processed/amazon_india_cleaned.xlsx`
- python checks: `notebooks/01_eda_and_cleaning.ipynb`
- covers kpis, monthly trend, category & top 10 products, order status + return/cancel rates, category returns/cancels, payment & fulfillment, state-wise numbers

## 3. data prep
- checks: 0 nulls, 0 dupes, kept dates as-is, `Discount_Pct` already decimal
- added cols: `Year`, `Month`, `Year_Month`, `Profit_Margin_Pct`
- returns & cancels: kept in data, split out in status counts, rates, and slicer so people don't confuse them with delivered orders

## 4. kpi formulas
- total sales = `SUM(Total_Sales_INR)` (~15.58 cr / ₹155,789,893.89)
- total profit = `SUM(Profit_INR)` (~3.32 cr / ₹33,167,008.49)
- total orders = `COUNTA(Order_ID)` (10,000)
- units sold = `SUM(Quantity)` (24,926)
- aov = total sales / total orders (₹15,578.99)
- profit margin % = total profit / total sales (21.29%)
- return rate % = returned / total orders (4.85%)
- cancel rate % = cancelled / total orders (5.00%)

## 5. preview
![Dashboard](screenshots/dashboard.png)

## 6. findings
1. electronics & mobiles carries most of the sales and profit.
2. margin stays pretty flat around 21.3% across 2024–2026.
3. 8,147 delivered, 868 shipped, 500 cancelled (5%), 485 returned (4.85%).
4. top products and top states pull a big chunk of revenue; payment/fulfillment split the rest.

## 7. what to do next
1. keep stock & margins tight on electronics & mobiles and top skus.
2. dig into categories with the worst return/cancel numbers first.
3. look at delivered sales separately from returns/cancels in monthly reviews.

## 8. how to use
click the category or order_status slicers and the kpis/charts shift. clear filters to go back to full 2024–2026.

## 9. limits
- past 2024–2026 orders only, no forecasts or refund aging.
- double-check slicer links in `dashboard/Amazon_India_Dashboard.xlsx` before grading.
