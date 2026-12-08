# Data Model

Defined in [`relationships.tmdl`](../powerbi/DataAnalystProject.SemanticModel/definition/relationships.tmdl) and the table files.
The model uses **Import** mode (compatibility level 1606). Relationships use the TMDL defaults unless stated otherwise:
**many-to-one**, **single** cross-filter direction, **active**.

## Architecture

The model is a **star schema** with two fact tables that share the `products` and `stores` dimensions:

```mermaid
erDiagram
    calendar ||--o{ sales : "Date"
    products ||--o{ sales : "Product_ID"
    stores   ||--o{ sales : "Store_ID"
    products ||--o{ inventory : "Product_ID"
    stores   ||--o{ inventory : "Store_ID"

    sales {
        int Sale_ID PK
        date Date FK
        int Store_ID FK
        int Product_ID FK
        int Units
    }
    inventory {
        int Store_ID FK
        int Product_ID FK
        int Stock_On_Hand
    }
    products {
        int Product_ID PK
        string Product_Name
        string Product_Category
        decimal Product_Cost
        decimal Product_Price
    }
    stores {
        int Store_ID PK
        string Store_Name
        string Store_City
        string Store_Location
        date Store_Open_Date
    }
    calendar {
        date Date PK
        int Year
        string Month_Name
        string Year_Month
    }
```

| Table | Type |
|---|---|
| `sales` | Fact (transactions) |
| `inventory` | Fact (stock snapshot, no date) |
| `products` | Dimension |
| `stores` | Dimension |
| `calendar` | Date dimension |
| `MeasuresData` | Measure container |
| `data_dictionary` | Stand-alone reference table (no relationships) |

## Relationships

| From (many side) | To (one side) | Cardinality | Cross-filter | Active | Created |
|---|---|---|---|---|---|
| `sales[Date]` | `calendar[Date]` | Many-to-one | Single | Yes | Manually |
| `sales[Product_ID]` | `products[Product_ID]` | Many-to-one | Single | Yes | Auto-detected |
| `sales[Store_ID]` | `stores[Store_ID]` | Many-to-one | Single | Yes | Auto-detected |
| `inventory[Product_ID]` | `products[Product_ID]` | Many-to-one | Single | Yes | Auto-detected |
| `inventory[Store_ID]` | `stores[Store_ID]` | Many-to-one | Single | Yes | Auto-detected |

Filters therefore flow **from the dimensions to the facts**: a product category or store slicer filters both `sales` and `inventory`, and a date filter affects only `sales`.

### Auto date/time relationships (hidden)

*Auto date/time* is enabled (`__PBI_TimeIntelligenceEnabled = 1`). Power BI created hidden local date tables and these relationships:

| From | To |
|---|---|
| `calendar[Date]` | `LocalDateTable_62b04ed9-…[Date]` |
| `stores[Store_Open_Date]` | `LocalDateTable_b4816a4f-…[Date]` |

`DateTableTemplate_a9670c91-…` is the template table Power BI uses for this feature.

## Design notes

- **Measures table:** all DAX measures are kept in `MeasuresData`, separate from data tables.
- **Date table:** `calendar` is contiguous (2022-01-01 → 2023-09-30) and covers every sales date, so `SAMEPERIODLASTYEAR` works. It is **not** marked as a date table in the model. The time-intelligence measures still work because the relationship uses a Date-typed column.
- **Inventory grain:** `inventory` has no date, so it is a point-in-time snapshot.
- **Model diagram:** the saved layout (single "All tables" diagram) is in `diagramLayout.json`. A screenshot of Model view should be added at `screenshots/data_model.png` (see README checklist).

## Manual verification needed (Power BI Desktop)

- Confirm cardinality and filter direction in *Model view → Manage relationships* (inferred here from TMDL defaults).
- Confirm that the model opens without errors after the `DataFolder` parameter was introduced in the PBIP version.
