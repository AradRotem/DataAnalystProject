# DAX Measures

All measures live in the `MeasuresData` table and are copied verbatim from
[`MeasuresData.tmdl`](../powerbi/DataAnalystProject.SemanticModel/definition/tables/MeasuresData.tmdl).
DAX table references are case-insensitive, so `Sales`, `Products`, `Inventory` and `'Calendar'` resolve to the model tables `sales`, `products`, `inventory` and `calendar`.

"Reference value" = the measure evaluated over the full dataset (no filters), reproduced independently from the raw CSVs
with the same logic (units × list price / cost). These values are useful for checking a refresh, but **should be confirmed in Power BI Desktop**.

## Summary

| # | Measure | Category | Format in model | Used in a visual | Reference value (all data) |
|---|---|---|---|---|---:|
| 1 | Total Revenue | Sales | Currency (USD) | Yes | 14,444,572.35 |
| 2 | Total COGS | Cost | Currency (USD) | No | 10,430,543.35 |
| 3 | Gross Profit | Profitability | *none set* | Yes | 4,014,029.00 |
| 4 | Gross Profit Margin | Profitability | General number | Yes | 0.2779 (27.79%) |
| 5 | Units Sold | Sales | Whole number | Yes | 1,090,565 |
| 6 | Active Stores | Stores | Whole number | No (used by #7) | 50 |
| 7 | Profit per Store | Stores | Currency (USD) | Yes | 80,280.58 |
| 8 | Revenue Previous Year | Time intelligence | Currency (USD) | No | – |
| 9 | YoY Revenue Growth | Time intelligence | General number | No | – |
| 10 | Gross Profit Previous Year | Time intelligence | Currency (USD) | No | – |
| 11 | YoY Profit Growth | Time intelligence | General number | Visual-level filter only | – |
| 12 | Profit Margin Previous Year | Time intelligence | General number | No | – |
| 13 | Profit Margin Change PP | Time intelligence | General number | No | – |
| 14 | Category Profit Contribution | Mix | General number | No | – |
| 15 | Stock Units | Inventory | Whole number | Yes | 29,742 |
| 16 | Total Inventory Records | Inventory | Whole number | No | 1,593 |
| 17 | Out of Stock Records | Inventory | Whole number | No | 77 |
| 18 | Out of Stock Rate | Inventory | General number | No | 0.0483 (4.83%) |

Currency format strings were changed from ₪ to USD in the PBIP to match the source data (display only; the `.pbix`, re-saved from the PBIP, uses USD too).

---

## Sales & profitability

### Total Revenue
```dax
Total Revenue =
SUMX(
    Sales,
    Sales[Units] *
    RELATED(Products[Product_Price])
)
```
**Calculation:** iterates every sales row and multiplies units sold by the product's retail price (looked up through the `sales → products` relationship).
**Business purpose:** top-line sales value; the core revenue KPI.

### Total COGS
```dax
Total COGS =
SUMX(
    Sales,
    Sales[Units] *
    RELATED(Products[Product_Cost])
)
```
**Calculation:** units sold × product unit cost, row by row.
**Business purpose:** cost of goods sold, needed to derive profit.

### Gross Profit
```dax
Gross Profit =
[Total Revenue] - [Total COGS]
```
**Business purpose:** absolute profit generated after product costs.

### Gross Profit Margin
```dax
Gross Profit Margin =
DIVIDE(
    [Gross Profit],
    [Total Revenue]
)
```
**Calculation:** profit as a share of revenue; `DIVIDE` returns BLANK on division by zero.
**Business purpose:** profitability efficiency, comparable across categories, stores and periods.

### Units Sold
```dax
Units Sold =
SUM(Sales[Units])
```
**Business purpose:** sales volume, independent of price.

## Store performance

### Active Stores
```dax
Active Stores =
DISTINCTCOUNT(Sales[Store_ID])
```
**Calculation:** number of distinct stores with at least one sale in the current filter context.

### Profit per Store
```dax
Profit per Store =
DIVIDE(
    [Gross Profit],
    [Active Stores]
)
```
**Business purpose:** normalises profit by store count, so location types with different numbers of stores (e.g. 3 Airport vs 29 Downtown) can be compared fairly.

## Time intelligence

These measures depend on `SAMEPERIODLASTYEAR('Calendar'[Date])`. The `calendar` table is contiguous and is related to `sales[Date]`.
The data covers **Jan 2022 – Sep 2023**, so prior-year values only exist for Jan–Sep 2023.

### Revenue Previous Year
```dax
Revenue Previous Year =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### YoY Revenue Growth
```dax
YoY Revenue Growth =
VAR PreviousRevenue = [Revenue Previous Year]
RETURN
    IF(
        ISBLANK(PreviousRevenue)
            || PreviousRevenue = 0,
        BLANK(),
        DIVIDE(
            [Total Revenue] - PreviousRevenue,
            PreviousRevenue
        )
    )
```
**Business purpose:** year-over-year revenue growth; returns BLANK when there is no comparable prior period.

### Gross Profit Previous Year
```dax
Gross Profit Previous Year =
CALCULATE(
    [Gross Profit],
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### YoY Profit Growth
```dax
YoY Profit Growth =
DIVIDE(
    [Gross Profit] - [Gross Profit Previous Year],
    [Gross Profit Previous Year]
)
```
**Business purpose:** year-over-year change in gross profit. Present in the report only as a hidden visual-level filter on the monthly profit line chart.

### Profit Margin Previous Year
```dax
Profit Margin Previous Year =
CALCULATE(
    [Gross Profit Margin],
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### Profit Margin Change PP
```dax
Profit Margin Change PP =
IF(
    NOT ISBLANK([Profit Margin Previous Year]),
    100 * (
        [Gross Profit Margin]
        - [Profit Margin Previous Year]
    )
)
```
**Calculation:** change in margin expressed in **percentage points** (e.g. 29.55% → 26.20% = −3.35).
**Business purpose:** separates profitability changes from volume changes.

## Product mix

### Category Profit Contribution
```dax
Category Profit Contribution =
DIVIDE(
    [Gross Profit],
    CALCULATE(
        [Gross Profit],
        REMOVEFILTERS(Products[Product_Category])
    )
)
```
**Calculation:** the share of gross profit contributed by the current category, relative to all categories (other filters such as date or store are kept).
**Business purpose:** shows which categories drive profit.

## Inventory

### Stock Units
```dax
Stock Units =
SUM(Inventory[Stock_On_Hand])
```

### Total Inventory Records
```dax
Total Inventory Records =
COUNTROWS(Inventory)
```

### Out of Stock Records
```dax
Out of Stock Records =
CALCULATE(
    COUNTROWS(Inventory),
    Inventory[Stock_On_Hand] = 0
)
```

### Out of Stock Rate
```dax
Out of Stock Rate =
DIVIDE(
    [Out of Stock Records],
    [Total Inventory Records]
)
```
**Business purpose:** share of store × product combinations currently out of stock – a stock-availability KPI.

> The `inventory` table has no date column, so inventory measures describe a single snapshot and are **not** filtered by the calendar.
> Filtering by date only affects inventory measures indirectly if a visual combines them with sales-based filters. *(Behaviour should be verified in Power BI Desktop.)*

---

## Formatting observations (no change made)

- `Gross Profit` has no format string.
- Ratio measures (`Gross Profit Margin`, `YoY Revenue Growth`, `YoY Profit Growth`, `Out of Stock Rate`, `Category Profit Contribution`) use *General number* instead of *Percentage*.

Changing format strings does not alter any calculation. These changes were not applied because they would change how the report looks. They are listed under *Future Improvements*.
