# Q51: Warehouse Design — Snowflake, Constellation & Grain (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q51` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 20 — OLTP vs OLAP & Grain-First Design](../../../Flashcards/dbms-warehousing/card-20/README.md), [Card 21 — Multidimensional Schemas](../../../Flashcards/dbms-warehousing/card-21/README.md) |

## Question
Select all correct statements about data warehouse schemas.

- **A.** Snowflaking can normalize dimension hierarchies into smaller tables
- **B.** A fact constellation can have multiple fact tables sharing dimensions
- **C.** A warehouse can contain only summarized data, never detailed facts
- **D.** Declaring the grain states what one fact row represents

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

Evaluating each statement:
- **A (True):** A **snowflake schema** normalizes denormalized star-schema dimension tables by splitting hierarchies into separate related tables (saving storage at the cost of extra joins).
- **B (True):** A **fact constellation** (or **galaxy schema**) contains multiple fact tables that share **conformed** dimension tables (e.g., `Sales` and `Shipping` sharing `Date`, `Product`, and `Location`).
- **C (False):** Data warehouses routinely store **atomic / detailed** transaction-level facts alongside aggregated summaries (materialized views / OLAP cubes).
- **D (True):** Declaring the **grain** explicitly defines the exact business entity/event represented by a single row of the fact table.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** **Star** = denormalized dimensions around 1 fact table; **Snowflake** = normalized dimension hierarchies; **Galaxy (Fact Constellation)** = multiple fact tables sharing conformed dimensions.
- **Concept Card:** [Card 20](../../../Flashcards/dbms-warehousing/card-20/README.md), [Card 21](../../../Flashcards/dbms-warehousing/card-21/README.md)
- **Navigation:** [← Previous](../q50/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q52/README.md)
