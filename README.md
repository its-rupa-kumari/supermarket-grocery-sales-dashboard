# Supermarket Grocery Sales Dashboard

Excel dashboard and analysis of the supplied Supermart Grocery sales dataset.

## Project files
- `data/Supermart Grocery Sales - Retail Analytics Dataset.csv` — original CSV copied unchanged from the supplied ZIP.
- `dashboard/Supermart_Grocery_Sales_Dashboard.xlsx` — Excel dashboard, analysis and data workbook.
- `screenshots/dashboard.png` and `screenshots/dashboard.pdf` — dashboard preview and PDF export (to be added).

## Dataset and preparation
The dataset contains 9,994 transaction rows and 11 fields: Order ID, Customer Name, Category, Sub Category, City, Order Date, Region, Sales, Discount, Profit and State. The provided dates span 2015–2018. The original CSV is retained unchanged. The workbook analyzes the supplied fields; Sub Category serves as the most detailed product grouping.

## KPIs
- Total sales: ₹14,956,982
- Total profit: ₹3,747,121.20
- Profit margin: 25.1% (total profit / total sales)
- Records/orders: 9,994 rows (row count; confirm unique Order IDs before calling this a distinct order count)
- Average discount: 22.7%

## Findings
The supplied workbook reports an overall profit margin of about 25.1%. Use the dashboard filters to compare sales and profit by region, category, sub-category and date.

## Recommendations
Compare profit alongside sales when prioritizing categories and sub-categories. Review discount levels with profit before expanding promotions.

## Limitations
Every source row is from Tamil Nadu. There are no payment, fulfillment, return or cancellation fields, so those measures cannot be analyzed from this dataset. The source does not establish whether each row represents a unique order.
