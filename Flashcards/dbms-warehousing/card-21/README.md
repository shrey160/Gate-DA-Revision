# Card 21: Multidimensional Schemas

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M7 — Data Warehousing, Schemas, OLAP Cubes & Measures |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 13 |
| **Related Checkpoint(s)** | — *(conceptual foundation for [Q14–Q16](../checkpoints/README.md#checkpoint-q14))* |
| **Cross-Subject Bridges** | Upstream: [Card 01](../card-01/README.md) (ER Mapping), [Card 11](../card-11/README.md) (Normalization), [Card 20](../card-20/README.md) (Grain-First) • Downstream: [Card 22](../card-22/README.md) (OLAP Ops) |

## Front Prompt
Compare Star, Snowflake, and Fact Constellation (Galaxy) schemas in structure and tradeoffs.

## Core Card Content
- **Star Schema:** One central **Fact table** (FKs + numeric measures) surrounded by **denormalized Dimension tables**. Fewer joins, faster OLAP queries, slight dimension redundancy.
- **Snowflake Schema:** Selected dimension tables are **normalized into sub-dimensions** (e.g., `Product → Subcategory → Category`). Saves dimension storage, but requires extra joins.
- **Fact Constellation (Galaxy):** **Multiple Fact tables** (e.g., `SalesFact`, `ShippingFact`) sharing **conformed dimensions** (e.g., `DateDim`, `ProductDim`).

> **Exam Trap:** A Fact table's PK is the composite of its dimension FKs **only if the grain guarantees uniqueness**; otherwise add a degenerate/line key (e.g., `line_id`).

## Deeper Explanation
- **Star vs. Snowflake tradeoff in practice:** Fact tables typically contain billions of rows, while dimension tables are tiny (thousands–millions of rows). Denormalizing dimensions in a Star schema adds negligible storage overhead compared to the fact table while eliminating multi-hop joins and making SQL much simpler for BI tools.
- **Note that snowflaking never touches the Fact table's grain:** Normalizing `ProductDim` into `Product → Subcategory → Category` changes only the dimension tables; `SalesFact` stays identical.
- **Conformed dimensions in a Galaxy schema:** Shared dimensions like `DateDim` and `ProductDim` use identical keys and definitions across `SalesFact` and `ShippingFact`, enabling accurate drill-across reports (always after aggregating each fact to the shared conformed grain!).
- **Degenerate dimension:** A transaction identifier (like `order_id` or `line_id`) kept directly inside the Fact table without its own separate Dimension table, used to preserve row-level grain uniqueness or group lines of the same invoice.

## Simple Worked Example
Compare schema tables for a retail analytics warehouse tracking sales and shipments:
- **Star:** `SalesFact(date_k, store_k, prod_k, line_id PK, qty, rev)` + flat `DateDim`, `StoreDim`, `ProductDim(prod_k, name, subcat, cat)`.
  *(Querying revenue by `cat` requires **1 join**: `SalesFact ⋈ ProductDim`.)*
- **Snowflake:** Split `ProductDim` into `Product(prod_k, name, subcat_k)` + `Subcategory(subcat_k, subcat, cat_k)` + `Category(cat_k, cat)`.
  *(Querying revenue by `cat` now requires **3 joins**: `SalesFact ⋈ Product ⋈ Subcategory ⋈ Category`.)*
- **Galaxy:** Add `ShippingFact(ship_date_k, warehouse_k, prod_k, ship_id PK, ship_cost)` sharing conformed `DateDim` and `ProductDim` with `SalesFact`.

## Practice & Cross-Links
- **Checkpoints:** — *(conceptual; supports [Q14](../checkpoints/README.md#checkpoint-q14))*
- **Related PYQs:** [Q50](../../../Pyqs/dbms-warehousing/q50/README.md), [Q51](../../../Pyqs/dbms-warehousing/q51/README.md)
- **Navigation:** [← Previous](../card-20/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-22/README.md)
