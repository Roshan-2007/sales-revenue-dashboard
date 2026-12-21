# Sales & Revenue Analysis Dashboard

An interactive dashboard that turns raw sales data into KPIs, trends and business insights. It is built in Excel and Power BI (DAX measures), plus a web version that opens in any browser.

**Repository:** https://github.com/Roshan-2007/sales-revenue-dashboard

**Live demo:** https://roshan-2007.github.io/sales-revenue-dashboard/

![Excel dashboard](https://github.com/Roshan-2007/sales-revenue-dashboard/blob/main/excel-dashboard.png)

## Objective

Analyse sales and revenue data: import it, track the key numbers, and explore it with charts, filters and slicers.

## Features

| Requirement | How it is covered |
| --- | --- |
| Import data from Excel, CSV or a database | Web dashboard: **Import Excel or CSV** button. Power BI: **Get data > Excel workbook**. Excel: data sits in the `Sales` table. |
| KPIs | Total revenue, units sold, orders, average order value, top product |
| Revenue trends and top products | Monthly revenue trend, top 5 products, revenue share by region, revenue by category |
| Charts, filters and slicers | Month, region, category and product slicers (dropdown filters in Excel) |
| Business insights | Best month, top product share, strongest and weakest region, month-on-month change |

## Tools

- **Excel:** Excel Table, `SUMIFS`/`COUNTIFS` formulas, dropdown filters, charts
- **Power BI Desktop:** data model, calendar table, DAX measures, slicers (see `powerbi/POWERBI_GUIDE.md`)
- **HTML, JavaScript:** Chart.js and SheetJS for the web dashboard
- **Python (pandas):** generating the sample dataset

## Repository structure

```
sales-revenue-dashboard/
├── index.html                      Web dashboard (GitHub Pages)
├── data/sample_sales.csv           Sample dataset
├── excel/Sales_Revenue_Dashboard.xlsx   Excel dashboard
├── powerbi/POWERBI_GUIDE.md        Power BI model, DAX and visuals
└── screenshots/                    Dashboard images
```

## Dataset

The data is **synthetic**, generated for demonstration (fixed random seed). It has 360 orders from 01 Jan 2026 to 30 Nov 2026, 7 products, 3 categories and 4 regions.

Columns: `Date`, `Product`, `Category`, `Region`, `Quantity`, `Unit Price`, `Revenue`.

## Key insights (sample data)

| KPI | Value |
| --- | --- |
| Total revenue | ₹15,274,300 |
| Units sold | 1,179 |
| Orders | 360 |
| Average order value | ₹42,429 |

Top 5 products:

| Rank | Product | Revenue | Share |
| --- | --- | --- | --- |
| 1 | Laptop | ₹7,728,000 | 50.6% |
| 2 | Phone | ₹3,708,000 | 24.3% |
| 3 | Monitor | ₹1,491,500 | 9.8% |
| 4 | Desk | ₹1,224,600 | 8.0% |
| 5 | Office Chair | ₹665,600 | 4.4% |

- **Laptop** alone brings in 50.6% of revenue, so the business depends heavily on a few high-priced items.
- **Electronics** is the strongest category with 84.6% of revenue.
- **South** is the strongest region (36.0%) and **West** the weakest (19.8%).
- The best month is **May** with ₹1,728,300.
- **Keyboard** is the lowest-selling product, so its price or promotion is worth reviewing.

## How to use

**Web dashboard:** open the live demo, or open `index.html` in a browser. Click **Import Excel or CSV** to load your own file with the headers `Date`, `Product`, `Category`, `Region`, `Quantity`, `Unit Price` (or `Revenue`). Click the region, category and product buttons to filter.

**Excel:** open `excel/Sales_Revenue_Dashboard.xlsx` and use the yellow dropdowns on the **Dashboard** sheet. Paste new rows into the **Data** sheet.

**Power BI:** follow `powerbi/POWERBI_GUIDE.md`.

## Author

Roshan Sheriff U, [GitHub](https://github.com/Roshan-2007), [LinkedIn](https://linkedin.com/in/roshan-sheriff-900566421)
