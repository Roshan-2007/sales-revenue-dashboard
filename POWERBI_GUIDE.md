# Power BI build guide

Use **Power BI Desktop** (free, Windows). Data: `excel/Sales_Revenue_Dashboard.xlsx`, table `Sales`.

## 1. Load the data

1. **Home > Excel workbook**, pick the file, tick only the **Sales** table, then **Load**.
2. Make sure the types are right: `Date` = Date, `Quantity` = Whole number, `Unit Price` and `Revenue` = Decimal number.

## 2. Calendar table

**Modeling > New table:**

```
Calendar =
ADDCOLUMNS(
    CALENDAR(MIN(Sales[Date]), MAX(Sales[Date])),
    "Month", FORMAT([Date], "MMM"),
    "MonthNo", MONTH([Date])
)
```

Sort `Calendar[Month]` by `MonthNo`, then drag `Calendar[Date]` onto `Sales[Date]` in Model view and mark it as the date table.

## 3. Measures

```
Total Revenue = SUM(Sales[Revenue])
Units Sold = SUM(Sales[Quantity])
Orders = COUNTROWS(Sales)
Avg Order Value = DIVIDE([Total Revenue], [Orders])
Top Product = MAXX(TOPN(1, VALUES(Sales[Product]), [Total Revenue]), Sales[Product])
MoM Growth % =
VAR PrevRev = CALCULATE([Total Revenue], DATEADD('Calendar'[Date], -1, MONTH))
RETURN DIVIDE([Total Revenue] - PrevRev, PrevRev)
```

## 4. Visuals

| Visual | Fields |
| --- | --- |
| Cards | Total Revenue, Units Sold, Orders, Avg Order Value, Top Product |
| Line chart | X: `Calendar[Month]`, Y: Total Revenue |
| Clustered bar chart | Y: Product, X: Total Revenue, filter Product to Top N = 5 by Total Revenue |
| Donut chart | Legend: Region, Values: Total Revenue |
| Clustered column chart | X: Category, Y: Total Revenue |
| Matrix | Rows: `Calendar[Month]`, Values: Total Revenue, MoM Growth % |

## 5. Slicers

`Calendar[Date]` (Between), Region (Tile), Category (Tile), Product (Dropdown).

## Quick method (no DAX)

Tick fields directly instead of writing measures: Revenue and Quantity into cards, Product and Revenue into a bar chart, Region and Revenue into a donut. Power BI sums them automatically.

## Check your numbers

| KPI | Value |
| --- | --- |
| Total revenue | ₹15,274,300 |
| Units sold | 1,179 |
| Orders | 360 |
| Average order value | ₹42,429 |
| Top product | Laptop |
