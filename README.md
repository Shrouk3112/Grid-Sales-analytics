# 📊 Grid Sales Dashboard — SQL + Power BI + Excel

An end-to-end sales analytics project analyzing 3 years of order data (2023–2025), built with SQL Server for data cleaning and merging, Power BI for interactive visualization, and Excel for supporting analysis.

![Grid Sales Overview](./Dashboard_Screenshots/overview_all.png)

## 📌 Project Overview

| Detail | Info |
|---|---|
| Tools | SQL Server (T-SQL), Power BI, Excel |
| Dataset | Grid Sales dataset (Kaggle) — Orders, Customers, Products |
| Period | 2023 – 2025 |
| Total Orders (after cleaning) | 4,432 |
| Total Revenue | 863.70K |
| Total Profit | $478K |
| Customers | 4.432K |
| Margin | 54.84% |
| Filters | Year, Quarter, and Metric Selector (Customers / Margin / Profit / Quantity / Revenue) |

The dashboard is filterable by Year and Quarter, and lets you switch the KPI trend chart between different metrics using the Metric Selector.

## 🧹 Data Cleaning & Merging (SQL)

- Combined 3 separate yearly order tables (`Orders_2023`, `Orders_2024`, `Orders_2025`) into a single `all_orders` CTE using `UNION ALL`
- Joined `all_orders` with `customers` (to bring in Region) and `products` (to bring in product name, category, price, base cost)
- Found and fixed missing `Revenue` values (17 rows in 2023, 13 in 2024, 11 in 2025) by creating a `CleanedRevenue` column: calculated as `Price × Quantity` whenever `Revenue` was null
- Fixed the `profit` calculation to use `CleanedRevenue` instead of the original `Revenue`, so rows with missing revenue don't end up with a missing profit too
- Found missing `CustomerID` values (11 rows in 2023, 7 in 2024, 6 in 2025) and filtered them out with `WHERE CustomerID IS NOT NULL`
- Created a `Week_Date` column using `DATEADD`/`DATEDIFF` to group orders by week for trend analysis
- Noted a date format inconsistency: `Orders_2023` and `Orders_2024` use `YYYY-MM-DD`, while `Orders_2025` uses `M/D/YYYY`
- Verified no duplicate `OrderID`s and no negative/zero values in `Quantity` or `Revenue`
- Final result: 4,432 clean rows out of 4,456 total (24 rows dropped due to missing CustomerID)

📄 [`Grid_Sales.SQL`](./Grid_Sales.SQL)

## 🖥️ Dashboard Views

### Overview — All Years (2023–2025)
![Overview All Years](./Dashboard_Screenshots/overview_all.png)

| KPI | Value |
|---|---|
| Revenue | 863.70K |
| Profit | $478K |
| # Customers | 4.432K |
| Margin | 54.84% |
| Top Category | Grinders & Brewers (57.9%) |

### Overview — 2025 Only
![Overview 2025](./Dashboard_Screenshots/overview_2025.png)

| KPI | Value |
|---|---|
| Revenue | 253.61K |
| Profit | $134K |
| # Customers | 1.277K |
| Margin | 52.43% |
| Top Category | Grinders & Brewers (56.6%) |

### Pricing Dashboard
![Pricing Dashboard](./Dashboard_Screenshots/pricing_dashboard.png)

A per-product breakdown across 2023–2025 showing revenue and margin % by year, highlighting which products carry the highest margins (e.g. Bi-Weekly Sampler Box, Espresso Lovers Quarterly Pack) versus lower-margin items (e.g. Chemex Filters, Branded Ceramic Mug).

## 💡 Key Insights

- ☕ **Grinders & Brewers is the dominant category**, making up more than half of total revenue (56–58%) across both the full period and 2025 alone
- 📈 **Sales show a clear year-end spike**, with a sharp peak visible around late November across all regions
- 🌍 **West is consistently the strongest-performing region** in the weekly trend chart, followed by East
- 💰 **Subscription-based products carry high margins** — Espresso Lovers Quarterly Pack sits around 75% margin, notably higher than one-off physical products
- 📦 **Accessories and hardware items (like Chemex Filters and Branded Ceramic Mug) have the lowest margins** (12–32%), suggesting tighter pricing on lower-cost goods
- 🧮 **Margin stayed relatively stable year over year** (~52–55%), showing consistent pricing strategy despite revenue fluctuations

## 🛠️ Tools & Techniques

- **SQL Server**: CTEs (`UNION ALL` to merge yearly tables), `LEFT JOIN`, `CASE WHEN` for handling missing values, `DATEADD`/`DATEDIFF` for weekly date grouping, `WHERE` filtering
- **Power BI**: data modeling connected directly to the SQL query, KPI cards, donut chart, stacked area chart, interactive Year/Quarter and Metric Selector filters
- **Excel**: raw data review, `VLOOKUP` to bring in customer region, manual merge of yearly orders into a `Master_Orders` sheet for supporting analysis

## 📂 Files in This Repo

| File | Description |
|---|---|
| `Grid_Sales.SQL` | Full SQL script — merging, cleaning, and joining the data |
| `Power Bi/` | Full Power BI report |
| `Sales_data_Combined.xlsx` | Excel workbook with raw sheets (Orders_2023/2024/2025, products, customers) and a merged `Master_Orders` sheet |
| `Dashboard_Screenshots/` | Dashboard images (overview — all years, overview — 2025, pricing dashboard) |

## 🚀 How to Use

1. Open the Power BI file in Power BI Desktop
2. Use the **Year/Quarter** filter to select a period, and check a box under **Metric Selector** (e.g. Revenue) for the KPI trend chart to display
3. Switch to the **Products** page for the pricing/margin breakdown
4. Review `Grid_Sales.SQL` for the full logic behind the numbers

## 👤 Author
Shoroq Mohamed

**Add your name here**
