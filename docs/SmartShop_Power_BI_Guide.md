# SmartShop Analytics — Power BI Dashboard

## Files

- **SmartShop_Dashboard.pbix** — the Power BI report. The data is stored inside the file, so it works without the CSV.
- **SmartShop_Dashboard_Preview.pdf** — a three-page visual preview of the report layout.
- **SmartShop_sample_sales.csv** — the original source file (3,000 orders).

## How to open

1. Install **Power BI Desktop** (free, Windows) if you do not have it.
2. Double-click **SmartShop_Dashboard.pbix**.
3. Use the tabs at the bottom to move between the three pages.

## What is in the report

### 1. Executive Overview

- KPI cards: total sales, total profit, profit margin, and orders.
- Year slicer: 2025 or 2026.
- Monthly sales line chart: 2026 compared with 2025.
- Annual sales column chart.
- Sales by category, orders by payment mode, and a short insight panel.

### 2. Products & Categories

- KPI cards: products, units sold, and average selling price.
- Year slicer.
- Sales and profit by category.
- Profit margin by category.
- Full 12-product table with sales, profit, and margin.
- Portfolio read-out with the main product actions.

### 3. Customers & Actions

- KPI cards: customers, repeat buyer rate, sales per customer, and UPI order share.
- Year slicer.
- Customer mix and sales by payment mode.
- Customer signals panel.
- A six-item priority action plan.

## How to use it

- Click a bar, line point, or donut slice to filter the other visuals on the page.
- Use **Ctrl + click** on a selected item to clear that selection.
- No year is selected at first, so all years are shown. Tick **2025** or **2026** in the Year slicer to filter a page.
- Hover over a chart to see exact values.

## Headline numbers from the CSV

| Metric | Value |
|---|---:|
| Total sales | ₹13,96,310 |
| Total profit | ₹2,52,404 |
| Profit margin | 18.1% |
| Orders | 3,000 |
| Units sold | 8,970 |
| Customers | 492 |
| Average order value | ₹465 |
| 2025 sales | ₹6,45,980 |
| 2026 sales | ₹7,50,330 |
| Sales growth in 2026 | 16.2% |
| Repeat buyers | 421 of 492 (85.6%) |
| UPI share of orders | 49.4% |

## Data notes

- The report uses the actual monthly values from **SmartShop_sample_sales.csv**. The original presentation showed an illustrative monthly split; those values are not used.
- All amounts are in Indian rupees (INR).
- Rounding may make a displayed value differ by a few rupees from a manual sum.
- The report contains helper fields for year, month, and customer type. A customer is counted as a repeat buyer when they have more than one order.
- The data is a snapshot inside the PBIX. Changing the CSV alone does not change the report. To update it, replace the Sales table in Power Query and rebuild the helper fields, or ask for a refresh with the new CSV.

## Checks done

- The saved PBIX file was read back with a Power BI file reader.
- Page count, visual positions, data bindings, and table row counts were checked.
- All 19 measures were evaluated and matched the CSV totals.
- The PDF preview was rendered and checked for clipped content.

**Not checked:** the PBIX was not opened in Power BI Desktop in this environment. Please open it once in Desktop and confirm that the visuals and slicers behave as expected.
