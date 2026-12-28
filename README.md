# SmartShop Sales Dashboard (Power BI)

![Executive Overview page](docs/images/preview_page1.png)

A Power BI dashboard for SmartShop retail sales. It is built from 3,000 real
orders in `data/SmartShop_sample_sales.csv` and has three pages:

1. **Executive Overview** — sales, profit, margin, orders, yearly growth, categories and payment modes.
2. **Products & Categories** — sales and margin for each category, and a table of all 12 products.
3. **Customers & Actions** — repeat buyers, sales per customer, payment mix and a six-item action plan.

## Headline numbers

| Metric | Value |
|---|---:|
| Total sales | ₹13,96,310 |
| Total profit | ₹2,52,404 |
| Profit margin | 18.1% |
| Orders | 3,000 |
| Units sold | 8,970 |
| Customers | 492 |
| Repeat buyers | 421 (85.6%) |
| Sales growth in 2026 | 16.2% |
| UPI share of orders | 49.4% |

All amounts are in Indian rupees (INR).

## What is in this repository

```
SmartShop-PowerBI-Dashboard/
├── README.md                              This page
├── .gitignore                             Files that Git should skip
├── data/
│   └── SmartShop_sample_sales.csv         Source data: 3,000 orders
├── dashboard/
│   └── SmartShop_Dashboard.pbix           The Power BI report (data is stored inside the file)
└── docs/
    ├── SmartShop_Dashboard_Preview.pdf    Three-page visual preview of the report
    ├── SmartShop_Power_BI_Guide.md        How to open and use the dashboard
    ├── SmartShop_Presentation_Script.pdf  Speaking script for the presentation
    ├── SmartShop_Presentation_Script.md   Same script as editable text
    ├── SmartShop_Analytics.pptx           The original stakeholder presentation
    └── images/                            Page images used in this README
```

## How to open the report

1. Install **Power BI Desktop** (free, for Windows).
2. Open `dashboard/SmartShop_Dashboard.pbix`.
3. Use the tabs at the bottom to move between the three pages.
4. Click a chart or slicer to filter the page. Hover over a chart to see exact values.

Want to read it without Power BI? Open `docs/SmartShop_Dashboard_Preview.pdf`.

## Data notes

- The report uses the actual monthly values from the CSV. The original
  presentation showed an illustrative monthly split; those values are not used.
- The data is stored inside the PBIX file, so the report opens without the CSV.
  Changing the CSV alone does not change the report. To update it, replace the
  Sales table with the new file in Power Query and refresh.
- A customer counts as a repeat buyer when they have more than one order.

## How to publish this repository on GitHub

1. Sign in at [github.com](https://github.com) and click **New repository**.
2. Give it a name, for example `smartshop-power-bi-dashboard`.
3. Choose **Public** or **Private**, then click **Create repository**.
4. On the next page, click **uploading an existing file**.
5. Extract this folder on your computer, then drag all its files and folders
   (including the hidden `.gitignore` file) into the upload box.
6. Type a short message, for example "Add SmartShop dashboard project", and click **Commit changes**.

The README you are reading now will show on the repository home page.

## License

No license is set. Add one (for example MIT for the code and documents, or a
restrictive license for the data) before you share the repository publicly.
