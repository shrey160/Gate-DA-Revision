# Card 20: OLTP vs OLAP & Grain-First Design

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M7 — Data Warehousing, Schemas, OLAP Cubes & Measures |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 13 |
| **Related Checkpoint(s)** | — *(conceptual foundation for [Q14–Q16](../checkpoints/README.md#checkpoint-q14))* |
| **Cross-Subject Bridges** | Upstream: [Card 07](../card-07/README.md) (Join fan-out trap), [Card 11](../card-11/README.md) (3NF/BCNF) • Downstream: [Card 21](../card-21/README.md) (Star/Snowflake/Galaxy) |

## Front Prompt
How do OLTP and OLAP differ, what is ETL vs ELT, and why must you declare fact grain first?

## Core Card Content
- **OLTP:** Short read/write operational transactions, current data, highly normalized (**3NF/BCNF**), indexed for point lookups.
- **OLAP (Warehouse):** **Subject-oriented, integrated, time-variant, nonvolatile** analytical history; bulk scans, grouping, denormalized schemas.
- **ETL vs ELT:** **ETL** transforms *before* loading into the warehouse; **ELT** loads raw data first and transforms *inside* the warehouse engine.
- **Grain:** Defines what **one row** of a Fact table represents (e.g., one order line vs daily product–store summary). **Never mix grains in one Fact table.**

> **Exam Trap:** Direct Fact-to-Fact joins (e.g., `SalesFact ⋈ ReturnsFact`) multiply measures unless both are first aggregated to a common conformed grain.

## Deeper Explanation
- **Inmon's 4 pillars of a Data Warehouse:**
  1. **Subject-oriented:** Organized around major subjects (Sales, Customers) rather than operational apps.
  2. **Integrated:** Harmonizes inconsistent naming, units, currencies, and keys across sources.
  3. **Time-variant:** Stores historical snapshots over months/years (every fact links to a Time/Date dimension).
  4. **Nonvolatile:** Data is append/load-only for reads—not continuously overwritten like OLTP rows.
- **Atomic vs. summarized facts:** A data warehouse *does* store atomic (finest-grain) transaction facts—not just pre-aggregated summaries! Atomic facts enable arbitrary drill-down and unexpected future queries.
- **Why grain must be declared FIRST:** Every dimension FK and every measure only makes sense relative to a single grain. Mixing *daily* totals and *monthly* totals in one `SalesFact` table causes any naïve `SUM(revenue)` to double-count!
- **Handling Fact-to-Fact analysis:** Identical to Card 07's fan-out trap! Aggregate `SalesFact` and `ReturnsFact` separately to `(date_key, product_key)` first, then outer-join the two summarized results.

## Simple Worked Example
Compare two rows in a retail warehouse:
- **Order-line grain:** `(order_id=101, line_no=1, date_key=20260401, store_key=5, product_key=88, qty=2, revenue=500)`.
  - If an order has 2 lines for the same `(date, store, product)` (e.g., gift wrap vs regular), the composite of dimension FKs alone is **not** unique → keep `order_id + line_no` (or unique `line_id`) as the PK!
- **Bad (mixed grain):** Inserting a row `(store_key=5, month='Apr', revenue=950000)` into the same table causes `SUM(revenue)` for April to count that `950000` **twice**.

## Practice & Cross-Links
- **Checkpoints:** — *(foundation for [Q14](../checkpoints/README.md#checkpoint-q14), [Q15](../checkpoints/README.md#checkpoint-q15), [Q16](../checkpoints/README.md#checkpoint-q16))*
- **Related PYQs:** [Q50](../../../Pyqs/dbms-warehousing/q50/README.md), [Q51](../../../Pyqs/dbms-warehousing/q51/README.md)
- **Navigation:** [← Previous](../card-19/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-21/README.md)
