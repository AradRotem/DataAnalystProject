# Data Cleaning & Preparation (Power Query)

All preparation happens in **Power Query (M)** inside the semantic model. There is no external ETL script and no separate "processed" dataset:
the cleaned tables exist only inside the Power BI model.
The M code below is copied from the TMDL partition definitions in
[`powerbi/DataAnalystProject.SemanticModel/definition/tables/`](../powerbi/DataAnalystProject.SemanticModel/definition/tables/).

## Portability change made for this repository

The original queries read each CSV from a hard-coded local path (a personal *Downloads* folder).
In the **PBIP** version in this repository, that path was replaced with a text **parameter**, `DataFolder`
(defined in [`expressions.tmdl`](../powerbi/DataAnalystProject.SemanticModel/definition/expressions.tmdl)):

```m
// before
Source = Csv.Document(File.Contents("C:\Users\<user>\Downloads\...\Mexico Toys Sale\sales.csv"), [...])
// after
Source = Csv.Document(File.Contents(DataFolder & "sales.csv"), [...])
```

No transformation step was changed, so analytical results are unchanged.
The `.pbix` file is the original snapshot and still uses the old absolute paths (see README → *Data Refresh*).

## Summary by table

| Table | Header handling | Type conversions | Cleaning steps |
|---|---|---|---|
| `sales` | Promote headers | Int64 IDs/units, `Date` → date | None needed (verified: no blanks, duplicates or orphans) |
| `products` | Promote headers | IDs → Int64, cost/price → text → **Currency** | Remove `$` symbol from `Product_Cost` and `Product_Price` before conversion |
| `stores` | Promote headers | `Store_Open_Date` → date | None |
| `inventory` | Promote headers | All columns → Int64 | None |
| `calendar` | **Not promoted** – column renamed to `Date` | text → date using **en-US** locale (`M/d/yyyy` source format) | Remove duplicates (×2); remove error rows (drops the original header row) |
| `data_dictionary` | **Not promoted** | All text | None (header row remains as a data row) |

## Step-by-step M code

### sales
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "sales.csv"),[Delimiter=",", Columns=5, Encoding=1255, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Sale_ID", Int64.Type}, {"Date", type date}, {"Store_ID", Int64.Type}, {"Product_ID", Int64.Type}, {"Units", Int64.Type}})
in
    #"Changed Type"
```

### products
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "products.csv"),[Delimiter=",", Columns=5, Encoding=1255, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Product_ID", Int64.Type}, {"Product_Name", type text}, {"Product_Category", type text}, {"Product_Cost", type text}, {"Product_Price", type text}}),
    #"Replaced Value" = Table.ReplaceValue(#"Changed Type","$","",Replacer.ReplaceText,{"Product_Cost", "Product_Price"}),
    #"Changed Type1" = Table.TransformColumnTypes(#"Replaced Value",{{"Product_Cost", Currency.Type}, {"Product_Price", Currency.Type}})
in
    #"Changed Type1"
```
Raw values look like `$9.99 ` (dollar sign and trailing space). The `$` is removed as text, then the column is converted to a fixed-decimal currency type.

### stores
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "stores.csv"),[Delimiter=",", Columns=5, Encoding=1255, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Store_ID", Int64.Type}, {"Store_Name", type text}, {"Store_City", type text}, {"Store_Location", type text}, {"Store_Open_Date", type date}})
in
    #"Changed Type"
```

### inventory
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "inventory.csv"),[Delimiter=",", Columns=3, Encoding=1255, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Store_ID", Int64.Type}, {"Product_ID", Int64.Type}, {"Stock_On_Hand", Int64.Type}})
in
    #"Changed Type"
```

### calendar
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "calendar.csv"),[Delimiter=",", Columns=1, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    #"Changed Type" = Table.TransformColumnTypes(Source,{{"Column1", type text}}),
    #"Renamed Columns" = Table.RenameColumns(#"Changed Type",{{"Column1", "Date"}}),
    #"Removed Duplicates" = Table.Distinct(#"Renamed Columns"),
    #"Changed Type1" = Table.TransformColumnTypes(#"Removed Duplicates",{{"Date", type text}}),
    #"Removed Duplicates1" = Table.Distinct(#"Changed Type1"),
    #"Changed Type with Locale" = Table.TransformColumnTypes(#"Removed Duplicates1", {{"Date", type text}}, "en-GB"),
    #"Changed Type2" = Table.TransformColumnTypes(#"Changed Type with Locale",{{"Date", type text}}),
    #"Changed Type with Locale1" = Table.TransformColumnTypes(#"Changed Type2", {{"Date", type date}}, "en-US"),
    #"Removed Errors" = Table.RemoveRowsWithErrors(#"Changed Type with Locale1", {"Date"})
in
    #"Removed Errors"
```
Notes:
- The source dates are `M/d/yyyy` (e.g. `1/13/2022`), so they are parsed with the **en-US** locale. This makes the result independent of the machine's regional settings.
- The header row is not promoted. The text `Date` fails date conversion and is removed by `Removed Errors`.
- Several steps (`Changed Type1`, `Changed Type with Locale` → text, `Changed Type2`, the second `Table.Distinct`) are redundant but harmless. They were kept so the model stays exactly as built.

### data_dictionary
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "data_dictionary.csv"),[Delimiter=",", Columns=3, Encoding=1255, QuoteStyle=QuoteStyle.None]),
    #"Changed Type" = Table.TransformColumnTypes(Source,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}})
in
    #"Changed Type"
```

## Missing values, duplicates and filtering

| Topic | What the project does | Verified on raw data |
|---|---|---|
| Missing values | No explicit null handling (none needed) | 0 blank fields in `sales`; no blanks observed in the other tables |
| Duplicates | Explicit `Table.Distinct` on `calendar` only | 0 duplicate `Sale_ID`; 0 duplicate store × product in `inventory`; 638 unique calendar dates |
| Error rows | `Table.RemoveRowsWithErrors` on `calendar` | Removes only the header text row |
| Row filtering | No rows are filtered out of `sales`, `products`, `stores` or `inventory` | – |
| Column selection | All source columns are kept | – |

## Encoding notes

- Most CSVs are read with code page **1255** (Windows-Hebrew), which was the default on the author's machine. All of these files are pure ASCII, so the result is the same under any code page.
- `calendar.csv` has a UTF-8 BOM and is read as UTF-8 (`65001`).

## Model-level preparation (DAX)

- Calculated date columns on `calendar` (`Year`, `Month Number`, `Month Name`, `Quarter`, `Year Month`, `Year Month Sort`). See [data_dictionary.md](data_dictionary.md).
- A dedicated `MeasuresData` table holds all measures. See [dax_measures.md](dax_measures.md).
