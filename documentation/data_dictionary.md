# Data Dictionary

Source: the six CSV files in [`data/raw/`](../data/raw/) and the TMDL table definitions in
[`powerbi/DataAnalystProject.SemanticModel/definition/tables/`](../powerbi/DataAnalystProject.SemanticModel/definition/tables/).
Column descriptions come from the dataset's own `data_dictionary.csv`. Data types are the **Power BI model types** as declared in TMDL.

> **Currency note:** the source dictionary states that `Product_Cost` and `Product_Price` are in **USD**.
> The PBIP model formats these columns and the monetary measures as **USD ($, en-US)**.
> The original model used a **₪ (ILS)** format string; this was corrected in the PBIP (display only, values unchanged). The `.pbix` was re-saved from the PBIP and also uses USD.

## Overview

| Table | Role | Rows (source CSV, excl. header) | Grain |
|---|---|---:|---|
| `sales` | Fact | 829,262 | One row per sales transaction line |
| `inventory` | Fact (snapshot) | 1,593 | One row per store × product (current stock on hand, no date) |
| `products` | Dimension | 35 | One row per product |
| `stores` | Dimension | 50 | One row per store |
| `calendar` | Dimension (date) | 638 | One row per day, 2022-01-01 → 2023-09-30 |
| `data_dictionary` | Reference (not used by visuals) | 19 (+ header row loaded as data) | One row per documented field |
| `MeasuresData` | Measure table | 1 (dummy) | Holds DAX measures only |

Hidden, auto-generated tables (`LocalDateTable_*`, `DateTableTemplate_*`) are created by Power BI's *Auto date/time* option and are not part of the source data.

---

## `sales`

| Column | Model type | Key | Description |
|---|---|---|---|
| `Sale_ID` | Int64 | PK (unique – verified: 0 duplicates) | Sale ID |
| `Date` | Date | FK → `calendar[Date]` | Date of the transaction |
| `Store_ID` | Int64 | FK → `stores[Store_ID]` | Store ID |
| `Product_ID` | Int64 | FK → `products[Product_ID]` | Product ID |
| `Units` | Int64 | – | Units sold (range 1–30) |

## `inventory`

| Column | Model type | Key | Description |
|---|---|---|---|
| `Store_ID` | Int64 | FK → `stores[Store_ID]`; composite PK with `Product_ID` (verified unique) | Store ID |
| `Product_ID` | Int64 | FK → `products[Product_ID]` | Product ID |
| `Stock_On_Hand` | Int64 | – | Stock quantity of the product in the store (0 = out of stock) |

## `products`

| Column | Model type | Key | Description |
|---|---|---|---|
| `Product_ID` | Int64 | PK | Product ID |
| `Product_Name` | Text | – | Product name |
| `Product_Category` | Text | – | Product category (5 values: Art & Crafts, Electronics, Games, Sports & Outdoors, Toys) |
| `Product_Cost` | Fixed decimal (Currency) | – | Product cost (USD). Source text such as `$9.99 ` is cleaned in Power Query |
| `Product_Price` | Fixed decimal (Currency) | – | Product retail price (USD) |

## `stores`

| Column | Model type | Key | Description |
|---|---|---|---|
| `Store_ID` | Int64 | PK | Store ID |
| `Store_Name` | Text | – | Store name (e.g. *Maven Toys Guadalajara 1*) |
| `Store_City` | Text | – | City in Mexico where the store is located (29 cities) |
| `Store_Location` | Text | – | Location type within the city (Airport, Commercial, Downtown, Residential) |
| `Store_Open_Date` | Date | – | Date when the store was opened (1992-09-18 → 2016-05-18) |

## `calendar`

| Column | Model type | Kind | Definition / Description |
|---|---|---|---|
| `Date` | Date | Source column, PK | Calendar date (contiguous, no gaps) |
| `Year` | Int64 | Calculated column | `YEAR('Calendar'[Date])` |
| `Month Number` | Int64 | Calculated column | `MONTH('Calendar'[Date])` |
| `Month Name` | Text | Calculated column | `FORMAT('Calendar'[Date], "MMM")` |
| `Quarter` | Text | Calculated column | `"Q" & QUARTER('Calendar'[Date])` |
| `Year Month` | Text | Calculated column | `FORMAT('Calendar'[Date], "YYYY-MM")` |
| `Year Month Sort` | Int64 | Calculated column | `YEAR('Calendar'[Date]) * 100 + MONTH('Calendar'[Date])` |

> `Month Name` has no *Sort by column* set in the model, so it sorts alphabetically unless a visual sorts it otherwise. *(Requires verification in Power BI Desktop.)*

## `data_dictionary`

| Column | Model type | Description |
|---|---|---|
| `Column1` | Text | Table name (`Table`) |
| `Column2` | Text | Field name (`Field`) |
| `Column3` | Text | Field description (`Description`) |

The query does not promote headers, so the header row (`Table, Field, Description`) is loaded as a data row. This table is not used by any visual.

## `MeasuresData`

| Column | Model type | Description |
|---|---|---|
| `Column` | (hidden) | Placeholder column created by `Row("Column", BLANK())` so the table can host measures |

All measures are documented in [dax_measures.md](dax_measures.md).

---

## Data quality checks (automated, on the raw CSVs)

| Check | Result |
|---|---|
| Blank / malformed rows in `sales` | 0 |
| Duplicate `Sale_ID` | 0 |
| `sales` rows with unknown `Product_ID` / `Store_ID` | 0 / 0 |
| `sales` dates outside `calendar` | 0 |
| `Units` ≤ 0 | 0 |
| Duplicate store × product in `inventory` | 0 |
| Negative `Stock_On_Hand` | 0 |
| Products never sold | 0 |
| `calendar` contiguous (no missing days) | Yes |
| Spelling: `Store_City` contains **"Cuidad de Mexico"** while store names use "Ciudad de Mexico" | Source typo, left unchanged |
