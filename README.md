# Mexico Toy Sales – Power BI Sales & Profitability Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-M-217346)
![DAX](https://img.shields.io/badge/DAX-148%20measures-0078D4)
![Format](https://img.shields.io/badge/Format-PBIP%20%2B%20PBIX-6E6E6E)

A three-page Power BI dashboard on **829,262 sales transactions** from **50 toy stores** across **29 Mexican cities** (Jan 2022 – Sep 2023).
All pages compare **Jan–Sep 2022 with Jan–Sep 2023**: the **Location** page covers store formats and cities, the **Gross Profit** page shows where profit comes from and why margin fell, and the **Sales & Trend** page shows the monthly and weekday rhythm of sales and basket size. A **Period** slicer on the Gross Profit page switches to all available data (Jan 2022 – Sep 2023), including Oct–Dec 2022.

Built by **Bar Ayash, Alex Victorov and Arad Rotem** as the final project of the **Data Analyst Program at the Hebrew University of Jerusalem**.

> ### ⬇️ [Download the dashboard + data (.zip, ~13 MB)](https://github.com/AradRotem/DataAnalystProject/releases/latest/download/DataAnalystProject.zip)
> One download with the Power BI report **and** all 6 source tables (CSV).
> 1. Extract the ZIP to `C:\`. This creates `C:\DataAnalystProject\`.
> 2. Double-click **`DataAnalystProject.pbix`**. The dashboard opens in the free [Power BI Desktop](https://aka.ms/pbidesktopstore) (Windows), with the data already loaded.
> 3. *Optional:* **Home → Refresh** reloads the data from the included CSVs, with no setup needed.
>
> Only want to look? [Download just the report (.pbix, ~10 MB)](https://github.com/AradRotem/DataAnalystProject/releases/latest/download/DataAnalystProject.pbix). To edit the data model with version control, see [Getting Started](#getting-started).

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Business Objectives](#business-objectives)
3. [Business Questions](#business-questions)
4. [Dataset](#dataset)
5. [Tools & Technologies](#tools--technologies)
6. [Data Cleaning & Preparation](#data-cleaning--preparation)
7. [Exploratory Data Analysis](#exploratory-data-analysis)
8. [Data Modeling](#data-modeling)
9. [DAX Measures & KPIs](#dax-measures--kpis)
10. [Dashboard Features](#dashboard-features)
11. [Dashboard Screenshots](#dashboard-screenshots)
12. [Key Findings](#key-findings)
13. [Business Recommendations](#business-recommendations)
14. [Repository Structure](#repository-structure)
15. [Getting Started](#getting-started)
16. [How to Configure the Data Source](#how-to-configure-the-data-source)
17. [How to Refresh the Data](#how-to-refresh-the-data)
18. [How to Modify the Project](#how-to-modify-the-project)
19. [Limitations](#limitations)
20. [Future Improvements](#future-improvements)
21. [Authors](#authors)

---

## Project Overview

**Maven Toys** is a (fictional) chain of toy stores in Mexico. The project takes the analyst's role: define the company's KPIs and success metrics, model the data, and build a dashboard to monitor them.

The work covers the full analytics workflow:
data loading and cleaning in **Power Query** → **star-schema** modeling → **DAX** KPIs including time intelligence → an interactive **Power BI** report → documented insights.

## Business Objectives

- Monitor **revenue and gross profit** over time.
- Understand **profitability by product category** and product.
- Compare **store performance** across location types (Airport, Commercial, Downtown, Residential).
- Track **inventory availability** (stock on hand, out-of-stock rate).

## Business Questions

1. How does gross profit develop month by month, and is it growing as fast as revenue? *(Gross Profit page)*
2. Which categories added or removed profit between 2022 and 2023, and what share of profit does each category earn? *(Gross Profit page)*
3. Which products earn the most profit, and which gained or lost the most profit between 2022 and 2023? *(Gross Profit page)*
4. Which store formats and cities drive growth, which formats earn the most revenue per store, and which stores underperform their local market? *(Location page)*
5. Where are stock-outs concentrated? *(analysed in [key_insights.md](documentation/key_insights.md))*

## Dataset

| File | Description | Rows |
|---|---|---:|
| `sales.csv` | Transactions: sale ID, date, store, product, units | 829,262 |
| `products.csv` | 35 products in 5 categories, with unit cost and retail price (USD) | 35 |
| `stores.csv` | 50 stores: name, city, location type, open date | 50 |
| `inventory.csv` | Current stock on hand per store × product | 1,593 |
| `calendar.csv` | Daily date table, 2022-01-01 → 2023-09-30 | 638 |
| `data_dictionary.csv` | Field descriptions supplied with the dataset | 19 |

**Source:** [Mexico Toy Sales – Maven Analytics Data Playground](https://mavenanalytics.io/data-playground/mexico-toy-sales), a sales and inventory dataset for a **fictitious** toy-store chain.
**License (per the publisher's dataset page): Public Domain.** The CSV files are included unchanged in [`data/raw/`](data/raw/), so no separate download is needed.
The dataset contains no personal or customer information.

Full field-level documentation: [documentation/data_dictionary.md](documentation/data_dictionary.md)

## Tools & Technologies

| Tool | Used for |
|---|---|
| Power BI Desktop | Data model, report and visuals |
| Power Query (M) | Data import, cleaning, type conversion, parameterised file paths |
| DAX | 148 measures in four measure tables (base KPIs, Location page, Gross Profit page, Sales & Trend page), including YoY time intelligence, ranking and dynamic text; calculated date columns |
| PBIP / TMDL / PBIR | Text-based project format for Git version control |
| Git & GitHub | Version control and portfolio publishing |

**Skills demonstrated:** data cleaning, dimensional (star-schema) modeling, DAX iterators (`SUMX` + `RELATED`), `CALCULATE` with filter modifiers (`REMOVEFILTERS`), time intelligence (`SAMEPERIODLASTYEAR`), safe division, KPI design, data visualisation, and business storytelling.

## Data Cleaning & Preparation

All preparation is done in Power Query:

- Promoted headers and set explicit data types (integers, dates, fixed-decimal currency).
- **Products:** stripped the `$` symbol from cost and price text (`"$9.99 "`), then converted to a currency type.
- **Calendar:** parsed `M/d/yyyy` text dates with the **en-US** locale (independent of regional settings), removed duplicates, and removed the error row created by the un-promoted header.
- **Stores:** corrected the city name spelling `Cuidad de Mexico` → `Ciudad de Mexico`, and added a `Format Label` column (e.g. *Airport (3 stores)*) for chart axes.
- **Products:** calculated columns group the 35 products into a **Price Tier** (*Under $10*, *$10 – $14.99*, *$15 and up*: 11 / 10 / 14 products) and a **Margin Tier** based on (price − cost) / price (*Low* under 25%, *Medium* 25–40%, *High* 40% and up: 13 / 11 / 11 products). Hidden sort columns keep the tiers in order.
- **Calendar:** `Month Name` is sorted by `Month Number`, so months appear in calendar order. A `Year Quarter` column (e.g. *Q1 2022*), sorted by a hidden `Year Quarter Sort`, drives the quarterly chart. `Day Name` (Monday–Sunday), sorted by a hidden `Day of Week`, drives the weekday chart.
- **Portability:** every source query reads from one `DataFolder` parameter instead of a hard-coded path.
- Validation on the raw data: no blank rows, duplicate sale IDs, orphan keys, non-positive units or dates outside the calendar.

Details and full M code: [documentation/data_cleaning.md](documentation/data_cleaning.md)

## Exploratory Data Analysis

Profiling of the raw data:

- **Period:** 2022-01-01 → 2023-09-30 (21 months; 2023 is partial).
- **Volume:** 829,262 transactions and 1,090,565 units. 83.1% of transactions are single-unit.
- **Catalogue:** 35 products in 5 categories, unit prices 2.99–39.99 and unit costs 1.99–34.99 (USD).
- **Stores:** 50 stores in 29 cities. 29 Downtown, 12 Commercial, 6 Residential, 3 Airport. Opened between 1992 and 2016.
- **Inventory snapshot:** 29,742 units on hand; 77 of 1,593 store × product combinations (4.83%) out of stock.

## Data Modeling

A **star schema**: two fact tables (`sales`, `inventory`) share the `products` and `stores` dimensions, and `sales` is linked to a dedicated `calendar` table.
All relationships are **many-to-one** with **single-direction** filtering. Base measures are kept in a separate `MeasuresData` table. The Location page has its own `Location Measures` table (60 measures), the Gross Profit page has a `Profit Measures` table (45 measures), and the Sales & Trend page has a `Trend Measures` table (25 measures). A small disconnected `Period` table feeds the Gross Profit page's period slicer and filters nothing by itself. The Gross Profit page also reuses the Jan–Sep profit and margin measures from `Location Measures`, so both pages show the same numbers. The Sales & Trend page also reuses the Jan–Sep revenue measures from `Location Measures`. **Do not delete `Location Measures`**: the Gross Profit and Sales & Trend pages depend on it.

```
              calendar
                 │ 1
                 │
                 ▼ *
 products 1 ──► sales ◄── 1 stores
     │ 1                     │ 1
     └──────► inventory ◄────┘
             *          *
```

Details: [documentation/data_model.md](documentation/data_model.md)

## DAX Measures & KPIs

| KPI | Measure | Logic |
|---|---|---|
| Revenue | `Total Revenue` | `SUMX(Sales, Sales[Units] * RELATED(Products[Product_Price]))` |
| Cost | `Total COGS` | `SUMX(Sales, Sales[Units] * RELATED(Products[Product_Cost]))` |
| Profit | `Gross Profit` | `[Total Revenue] - [Total COGS]` |
| Margin | `Gross Profit Margin` | `DIVIDE([Gross Profit], [Total Revenue])` |
| Volume | `Units Sold` | `SUM(Sales[Units])` |
| Store efficiency | `Profit per Store` | `DIVIDE([Gross Profit], DISTINCTCOUNT(Sales[Store_ID]))` |
| Growth | `YoY Revenue Growth`, `YoY Profit Growth`, `Profit Margin Change PP` | `SAMEPERIODLASTYEAR` comparisons |
| Mix | `Category Profit Contribution` | Profit ÷ profit with `REMOVEFILTERS(Products[Product_Category])` |
| Inventory | `Stock Units`, `Out of Stock Rate` | Stock on hand; share of records with zero stock |

All 18 measures, with formulas and explanations: [documentation/dax_measures.md](documentation/dax_measures.md)

**Location page measures** (`Location Measures` table, grouped in display folders):

| KPI | Measure | Logic |
|---|---|---|
| Revenue Jan–Sep | `Revenue 2022 (Jan-Sep)`, `Revenue 2023 (Jan-Sep)` | `CALCULATE([Total Revenue], 'calendar'[Year] = …, KEEPFILTERS('calendar'[Month Number] <= 9))` |
| Growth | `Revenue YoY %`, `Revenue YoY $` | 2023 vs 2022, same months |
| Store efficiency (main KPI) | `Revenue per Store 2023` | Revenue ÷ number of stores in the selection |
| Network breadth | `% Stores Grew` | Share of stores whose 2023 revenue is above 2022 |
| Local market | `City YoY %` | Growth of the store's whole city, to tell a store problem from a market problem |
| Outliers | `Watchlist Group` | Top 3 stores by 2023 revenue + every store with negative YoY |
| Dynamic text | `Card Store Sub`, `Card Store Extra` and the matching measures for the other cards | Card subtitles and second lines that update with the slicers |
| Conditional colors | `Card Store Color`, `City YoY Color` and similar | Green for growth, red for decline |

Source: [`Location Measures.tmdl`](powerbi/DataAnalystProject.SemanticModel/definition/tables/Location%20Measures.tmdl)

**Gross Profit page measures** (`Profit Measures` table):

| KPI | Measure | Logic |
|---|---|---|
| Profit growth | `Gross Profit YoY $`, `Gross Profit YoY %` | `Gross Profit 2023 (Jan-Sep)` vs `Gross Profit 2022 (Jan-Sep)` |
| Period switch | `Period Is All`, `Period Max Month` | Reads the `Period` slicer: last month included is 9 (Jan–Sep) or 12 (all data) |
| Period-aware profit | `GP 2022 (Period)`, `GP 2023 (Period)`, `Margin 2022 (Period)`, `Margin 2023 (Period)` | `CALCULATE([Gross Profit], 'calendar'[Year] = …, KEEPFILTERS('calendar'[Month Number] <= [Period Max Month]))` |
| Quarterly trend | `GP (Period Months)` | Gross profit for the months in the selected period, by quarter and category |
| Both years together | `GP Both Years (Period)`, `Margin Both Years (Period)` | 2022 + 2023 for the months in the selected period (KPI cards and donut) |
| Mix | `Profit Share Both Years (Period)` | Profit ÷ profit with `ALLSELECTED(products)` |
| Products | `Top 10 Profit 2022`, `Top 10 Profit 2023`, `Top Product`, `Top Product Profit Share` | `RANKX` by profit in both years together, excluding *Magic Sand*; `TOPN(1, …)` over all products |
| Gains and losses | `Gross Profit Change (Period)`, `Product Profit Change (Top and Bottom 5)`, `Product Change Color` | 2023 minus 2022 profit; keeps the 5 largest gains and 5 largest losses among products sold in both years, colored by sign |
| Dynamic text | Card and chart titles, card subtitles | Text measures that state the selected period and update with the slicers |

Source: [`Profit Measures.tmdl`](powerbi/DataAnalystProject.SemanticModel/definition/tables/Profit%20Measures.tmdl)

## Dashboard Features

Three report pages (1920 × 1080).

### Page 1 – Location (Network & Geographic Performance)

Compares **Jan–Sep 2022 with Jan–Sep 2023** (a hidden page filter keeps only months 1–9, since 2023 ends in September).

| # | Visual | Type | What it answers |
|---|---|---|---|
| 1–4 | KPI cards | Card | Avg. revenue per store (main KPI), % of stores that grew, highest-yield format, top revenue city |
| 5 | Store format | Column + line combo | Total revenue per format, 2022 vs 2023 (columns), with revenue per store 2023 (line) |
| 6 | Every store: size vs growth | Scatter | All 50 stores: 2023 revenue (x) vs YoY % (y), colored by format |
| 7 | Top 6 cities | Column + line combo | Revenue per city, 2022 vs 2023 (columns), with YoY growth % (line) |
| 8 | Store outlier watchlist | Table | Top 3 stores by revenue and all declining stores, with their city's growth; green = growth, red = decline |

Interactivity: slicers for **City**, **Month** and **Store Location**, and a **Reset Filters** button.

### Page 2 – Gross Profit (Where Profit Comes From)

A **Period** slicer controls the time window:

- **Jan–Sep (like-for-like)**, the default: uses only Jan–Sep of 2022 and 2023. The profit, margin and top-product cards and the donut cover both years together; the line below each card's number shows each year separately.
- **All data (Jan 2022 – Sep 2023)**: includes Oct–Dec 2022. Titles state which months are included.

The profit-growth card always compares Jan–Sep, because 2023 has no Oct–Dec data. In *All data* mode, the gains-and-losses and Top 10 charts set 9 months of 2023 against 12 months of 2022, so part of a decline can come from the missing months. Use the Jan–Sep mode for a fair comparison.

| # | Visual | Type | What it answers |
|---|---|---|---|
| 1–4 | KPI cards | Card | Gross profit (main KPI) and gross margin for both years, profit growth vs revenue growth, top profit product. The line below each number (a separate transparent card) gives the per-year split or comparison |
| 5 | Monthly profit and margin | Column + line combo | Gross profit per month, 2022 vs 2023 (columns), with gross margin % for each year (lines) |
| 6 | Product profit gains and losses | Bar chart | The 5 products whose profit grew most (blue) and the 5 whose profit fell most (red), 2023 vs 2022; only products sold in both years |
| 7 | Share of profit by category | Donut | Each category's share of the two-year profit, with the total in the center; tooltip shows share and margin |
| 8 | Top 10 products | Clustered bar | The ten most profitable products of both years together, with 2022 and 2023 side by side; *Magic Sand* (9th overall) is excluded, as the chart states |
| 9 | Quarterly profit by category | Line chart | How each category's profit developed quarter by quarter (Q4 2022 appears in *All data* mode) |

Interactivity: slicers for **Period**, **Product Category**, **Price Tier** and **Product Margin Tier**, a **Reset Filters** button, and cross-filtering between visuals.

The page's own filters are product-focused (what is sold, at what price and margin), so they don't repeat the store and city analysis of the Location page.

### Page 3 – Sales & Trend (Monthly Rhythm and Year-over-Year Growth)

Compares **Jan–Sep 2022 with Jan–Sep 2023** month by month and weekday by weekday.

| # | Visual | Type | What it answers |
|---|---|---|---|
| 1–4 | KPI cards | Card | Revenue 2023 (main KPI), number of transactions, average transaction value, strongest weekday |
| 5 | Bottom line | Card (dynamic text) | One-sentence summary that updates with the filters |
| 6 | Monthly revenue | Column + line combo | Revenue per month, 2022 vs 2023 (columns), with YoY % (line) |
| 7 | Average daily revenue by weekday | Clustered column | Revenue divided by the number of calendar days, for each weekday, 2022 vs 2023 |
| 8 | Average transaction value by month | Line chart | Revenue per transaction each month, 2022 vs 2023 |
| 9 | Revenue by category | Table | Revenue 2022 and 2023 by category, with change in $ and %, sorted by revenue change |

Interactivity: slicers for **Product Category**, **Store City** and **Store Location**, a **Reset Filters** button, and cross-filtering between visuals.

## Dashboard Screenshots

### Location page

![Location page: KPI cards, total revenue and revenue per store by format, store size vs growth scatter, top 6 cities with YoY growth, store outlier watchlist](screenshots/location.png)

### Gross Profit page

![Gross Profit page: KPI cards, monthly gross profit and margin, top 5 product profit gains and losses, share of profit by category, top 10 products 2022 vs 2023, quarterly profit by category](screenshots/gross_profit.png)

### Sales & Trend page

![Sales & Trend page: KPI cards, monthly revenue with YoY %, average daily revenue by weekday, average transaction value by month, revenue by category](screenshots/sales_trend.png)

*Captured in Power BI Desktop from the PBIP (canvas at 60% zoom, no filters).*

<!-- Additional screenshots to add later:
### Data model
![Data model](screenshots/data_model.png)

### Power Query transformations
![Power Query](screenshots/power_query.png)
-->

## Key Findings

Calculated from the raw data with the same logic as the DAX measures. Values are in USD. Jan–Sep comparisons are used because 2023 is a partial year.

| KPI (full period) | Value |
|---|---:|
| Total Revenue | 14,444,572 |
| Gross Profit | 4,014,029 |
| Gross Profit Margin | 27.79% |
| Units Sold | 1,090,565 |
| Profit per Store | 80,281 |
| Out-of-Stock Rate | 4.83% |

1. **Growth with shrinking margin.** Comparing Jan–Sep 2023 with Jan–Sep 2022, revenue grew **+30.9%** but gross profit grew only **+16.0%**. Margin fell from **29.55% to 26.20%** (−3.35 pp).
2. **Product-mix shift.** Art & Crafts revenue more than tripled (+252%). Electronics, the highest-margin category (44.6% overall), **fell 27.8%** in revenue and 39.1% in profit.
3. **Toys vs Electronics.** Toys earns 35.3% of revenue at the lowest margin (21.2%). Electronics earns 24.9% of profit from 15.6% of revenue.
4. **Profit concentration.** One product, *Colorbuds*, earns **≈21% of total gross profit**. *Lego Bricks* earns 16.5% of revenue at a 12.5% margin.
5. **Airport stores** earn **126k profit per store**, compared with ~77k for every other location type. This is based on only 3 stores.
6. **Seasonality.** December 2022 was the most profitable month, with revenue 33% above November.
7. **Stock-outs** are highest in **Toys (7.4%)** and **Residential stores (7.6%)**.

Full analysis with supporting tables: [documentation/key_insights.md](documentation/key_insights.md)

### Gross Profit findings (Jan–Sep 2023 vs Jan–Sep 2022)

1. **Profit lags revenue.** Gross profit rose **+16.0%** (+$252K, from $1.57M to **$1.82M**) while revenue rose +30.9%, so margin fell **3.3 points to 26.2%**.
2. **Category shift.** Art & Crafts added **+$336K**, Sports & Outdoors +$66K, Games +$34K and Toys +$27K. **Electronics removed −$210K**.
3. **When it happened.** Electronics profit fell in every quarter, from $200K in Q1 2022 to $101K in Q3 2023. Art & Crafts jumped in Q4 2022 ($54K → $128K) and stayed above $155K in every quarter of 2023.
4. **New profit mix.** In Jan–Sep 2023, Art & Crafts earned the largest share of profit (**26.3%**), ahead of Toys (25.8%), Electronics (17.9%), Games (16.2%) and Sports & Outdoors (13.7%). Over Jan–Sep of both years together (the donut), Toys leads with 26.9%, followed by Electronics with 25.4%.
5. **Low-margin products grew fastest.** Products with a margin under 25% grew gross profit **+45.1%** (revenue +53.7%), against +16.0% for all products, at a margin of only 13.1%. Faster growth of these products is one reason overall margin fell.
6. **Top product, and the biggest loss.** *Colorbuds* is still the most profitable product in 2023 (12.8% of profit, at a 53.4% margin), but its profit fell from $497K to $233K (**−$264K**), the largest drop of any product.
7. **Biggest gains.** *Barrel O' Slime* (+$112K), *Magic Sand* (+$108K) and *Etch A Sketch* (+$96K), all in Art & Crafts, added the most profit. *Etch A Sketch* had no sales in Jan–Sep 2022, so the gains-and-losses chart, which only covers products sold in both years, leaves it out.

### Location findings (Jan–Sep 2023 vs Jan–Sep 2022)

1. **Like-for-like growth.** No store has opened since 2016, so the growth comes from the same 50 stores. Avg. revenue per store rose **+30.9%**, from $106.4K to **$139.2K**.
2. **Broad-based.** **47 of 50 stores (94%)** grew; only 3 declined.
3. **Downtown is the backbone:** 29 stores, 57% of revenue, +$1.00M.
4. **Airport is the most productive format:** **$213.2K per store**, 1.65× Commercial ($129.4K), and the fastest growth (**+37.5%**). This rests on only 3 stores.
5. **Cities.** Ciudad de Mexico leads in total revenue ($785.8K) and revenue per store ($196.5K). **Puebla (+37.7%)** and **Guanajuato (+34.2%)** grow fastest among the top 6.
6. **Decliners are store-level issues.** **Monterrey 1 (−16.6%)** and **Guadalajara 4 (−4.2%)** fell while their cities grew (+29.2% and +20.6%). Aguascalientes 1 (−2.6%) is its city's only store.

## Business Recommendations

1. Investigate and recover the **Electronics** decline, the biggest lever on overall margin.
2. Review **Art & Crafts** pricing and cost as it scales.
3. Reduce dependence on a single product (**Colorbuds**) and grow other high-margin lines.
4. Revisit **Lego Bricks** pricing or supplier cost.
5. Prioritise replenishment for **Toys** and **Residential** stores.
6. Evaluate the **Airport** format for expansion, after validating it on a larger sample.
7. Plan stock and staffing around the **Q4 / December** peak.
8. Review the management and operations of **Monterrey 1** and **Guadalajara 4**, which declined inside growing cities.
9. Treat **Puebla** and **Guanajuato** as growth markets; Puebla still has the lowest revenue per store of the top 6 cities, so the existing stores have room to grow.

## Repository Structure

```
DataAnalystProject/
│
├── data/
│   └── raw/                               # Original CSV files (unchanged, Public Domain)
│       ├── calendar.csv
│       ├── data_dictionary.csv
│       ├── inventory.csv
│       ├── products.csv
│       ├── sales.csv
│       └── stores.csv
│
├── powerbi/
│   ├── DataAnalystProject.pbix            # Ready-to-open report (data included), saved from the PBIP
│   ├── DataAnalystProject.pbip            # Power BI Project entry point (open this to edit/refresh)
│   ├── DataAnalystProject.Report/         # Report definition (PBIR, JSON)
│   └── DataAnalystProject.SemanticModel/  # Semantic model: tables, M queries, DAX (TMDL)
│
├── screenshots/
│   ├── location.png                       # Location page captured in Power BI Desktop
│   ├── gross_profit.png                   # Gross Profit page captured in Power BI Desktop
│   └── sales_trend.png                    # Sales & Trend page captured in Power BI Desktop
│
├── documentation/
│   ├── data_dictionary.md
│   ├── data_cleaning.md
│   ├── data_model.md
│   ├── dax_measures.md
│   └── key_insights.md
│
├── README.md
└── .gitignore
```

There is no `data/processed/` folder: all transformations run inside Power Query, so the cleaned data exists only in the model.

## Getting Started

### What you need

| Requirement | Details |
|---|---|
| Operating system | **Windows** 10 or 11 (Power BI Desktop is Windows-only) |
| Power BI Desktop | Free. Install from the [Microsoft Store](https://aka.ms/pbidesktopstore) or the [Microsoft Download Center](https://www.microsoft.com/download/details.aspx?id=58494). Use a recent version, since the project was saved with a late-2026 release. |
| Git | *Optional.* Only needed to clone. You can download a ZIP instead. |
| Accounts / credentials | **None.** No database, API, gateway, password or Power BI account is needed. |

**Connection mode:** the model uses **Import** mode. Data is loaded from local CSV files into the model; there is no DirectQuery or live connection.

### Step 1 – Download the project

**Option A – with Git**

```bash
cd C:\
git clone https://github.com/AradRotem/DataAnalystProject.git
cd DataAnalystProject
```

Cloning into `C:\` creates `C:\DataAnalystProject\`. That is the project's **default data location**, so the report refreshes without any configuration.

> **"Filename too long" error?** Power BI generates some long file names inside `powerbi/…SemanticModel/`. Windows limits paths to 260 characters by default, so keep the project in a **short folder** (the parent path should be under ~140 characters, e.g. `C:\` or `C:\Projects\`), or enable long paths in Git once:
> ```bash
> git config --global core.longpaths true
> ```

**Option B – without Git (Download ZIP)**

1. Open <https://github.com/AradRotem/DataAnalystProject>.
2. Click the green **Code** button, then **Download ZIP**.
3. Right-click the downloaded ZIP, choose **Extract All…**, and extract it to `C:\`.
4. GitHub names the extracted folder `DataAnalystProject-main`. Rename it to **`DataAnalystProject`** so the path is `C:\DataAnalystProject\`. Otherwise, follow [How to Configure the Data Source](#how-to-configure-the-data-source).
   Extracting to a short location such as `C:\` also avoids Windows' path-length limit (see the note above).

### Step 2 – Open the report

There are two ways to open the project:

| File | Best for | Notes |
|---|---|---|
| `powerbi\DataAnalystProject.pbix` (also on the [Releases page](https://github.com/AradRotem/DataAnalystProject/releases/latest)) | **Just exploring** the dashboard | Data is already inside the file. Double-click to open, no setup. Can also be refreshed, using the same `DataFolder` parameter as the PBIP. |
| `powerbi\DataAnalystProject.pbip` | **Refreshing, editing, version control** | Opens the text-based project (report + semantic model folders). Reads the CSVs through the `DataFolder` parameter. |

If you open the `.pbip` and the visuals are empty or show errors, refresh the data ([Step 3](#how-to-refresh-the-data)). The cached data model is deliberately not stored in Git.

### Step 3 – Explore the dashboard

- Use the **slicers** at the top of each page (category, location, month) to filter. **Reset Filters** clears them.
- Click a **bar**, **donut slice** or **line point** to cross-filter the other visuals on the page. Click it again to clear the filter.
- Hover over any data point for a tooltip with exact values. On the Gross Profit donut, the tooltip also shows profit share and margin.

## How to Configure the Data Source

All six tables are read from one Power Query **text parameter** called **`DataFolder`**.
Power BI Desktop does not support relative file paths, so the folder must be an absolute path that **ends with a backslash**.

| Default value |
|---|
| `C:\DataAnalystProject\data\raw\` |

If your copy is somewhere else, for example `D:\Work\DataAnalystProject`:

1. Open `powerbi\DataAnalystProject.pbip`.
2. Go to **Home → Transform data → Edit parameters**.
3. Change **DataFolder** to your folder, for example `D:\Work\DataAnalystProject\data\raw\`, including the final `\`.
4. Click **OK**. If Power BI asks you to apply changes, click **Apply changes**.

No credentials are needed. If Power BI asks for **privacy levels** for the local files, choose *Organizational* (or *Public*) and continue.

## How to Refresh the Data

1. Open `powerbi\DataAnalystProject.pbip`.
2. Make sure `DataFolder` points to your `data\raw\` folder (see above).
3. Click **Home → Refresh**. Loading the 829k-row sales table takes a few seconds to a minute.
4. Check the reference totals after a successful refresh: Total Revenue **$14,444,572.35**, Gross Profit **$4,014,029.00**, Units Sold **1,090,565** (full period, no filters).

To use **new data**, replace the CSV files in `data\raw\` with files that have the **same names and columns**, then refresh.

> **About the `.pbix` file:** it was saved from the PBIP after a successful refresh, so it contains the same model, data and `DataFolder` parameter.
> You can refresh it the same way: set `DataFolder` in *Transform data → Edit parameters*, then click **Refresh**.
> The `.pbip` remains the source of truth for version control. After changing the PBIP, regenerate the PBIX with **File → Save as → Power BI file (*.pbix)**.

## How to Modify the Project

- **Edit visuals:** open the `.pbip`, change the report in *Report view*, then **File → Save**. Changes are written as JSON under `DataAnalystProject.Report/`.
- **Edit or add DAX measures:** in *Data* or *Model view*, select the `MeasuresData` table, then **New measure** (or edit an existing one). Measures are stored in `DataAnalystProject.SemanticModel/definition/tables/MeasuresData.tmdl`.
- **Edit Power Query steps:** **Home → Transform data**. Queries are stored in each table's `.tmdl` file.
- **See exactly what changed:** because the PBIP is plain text, `git diff` shows every change to measures, queries and visuals.
- **Save your own version:**
  - *With Git:* fork this repository on GitHub, clone your fork, then commit and push your changes.
  - *Without Git:* save your copy anywhere with **File → Save as**, as either `.pbip` or `.pbix`.

Files such as `.pbi/cache.abf` and `.pbi/localSettings.json` are created automatically on your computer and are excluded by `.gitignore`. Do not commit them.

### Interactive online version

No public Power BI Service link is published. To share an interactive version, publish from Power BI Desktop (**Home → Publish**) to a workspace and share it with specific people.
Avoid *Publish to web* unless you intend everything in the model to be public.

## Limitations

- **Partial year:** 2023 covers Jan–Sep only, so year-over-year comparisons use Jan–Sep. The Gross Profit page's *All data* mode shows Oct–Dec 2022 (including the December peak), but those months have no 2023 counterpart.
- **Static prices:** each product has one cost and price, with no history, discounts or returns.
- **Inventory** is an undated snapshot, so it cannot be analysed over time. The report has no inventory page.
- **Gross profit only:** profit is revenue minus product cost. There is no data on rent, staff or other operating costs, so net profit cannot be calculated.
- **Location page compares revenue only:** the data has no rent, staff or other store operating costs, so revenue per store is not profit per store.
- **Windows only:** Power BI Desktop does not run on macOS or Linux without a Windows virtual machine.
- No customer, marketing or store-size data, so findings are descriptive, not causal.

## Future Improvements

- Add screenshots of the data model and the Power Query steps.
- Apply percentage formats to the ratio measures in `MeasuresData`.
- Mark `calendar` as a date table and turn off *Auto date/time*.
- Publish to Power BI Service with scheduled refresh.

## Authors

This project was built jointly by a team of three, as the final project of the Data Analyst Program at the Hebrew University of Jerusalem:

- **Bar Ayash**: GitHub [@BarAyash](https://github.com/BarAyash)
- **Alex Victorov**: GitHub [@AlexVic1](https://github.com/AlexVic1)
- **Arad Rotem**: GitHub [@AradRotem](https://github.com/AradRotem)

---

*Dataset: Maven Analytics, Mexico Toy Sales (Public Domain). No license has yet been chosen for the authors' own work (report, model and documentation). Until one is added, all rights are reserved by the authors.*
