# Q50: Warehouse Design — Fact Table Grain & Surrogate Key (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q50` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 20 — OLTP vs OLAP & Grain-First Design](../../../Flashcards/dbms-warehousing/card-20/README.md), [Card 21 — Multidimensional Schemas](../../../Flashcards/dbms-warehousing/card-21/README.md) |

## Question
A sales fact table is declared to have one row per order line. Which key choice remains valid even when two lines share every dimension key?

- **A.** `product_key` alone
- **B.** The dimension-key combination must always be unique
- **C.** A unique `line_id`
- **D.** `revenue` alone

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C — A unique `line_id`**

Because the problem explicitly allows two distinct order lines to share identical values for **every** dimension key (e.g., two separate line items on the same day, store, customer, and product), the composite set of dimension foreign keys is **not unique**.

A **surrogate/degenerate unique key** such as `line_id` (or `(order_id, line_no)`) uniquely identifies every single fact row and faithfully enforces the declared grain ("one row per order line").

Why the other options are incorrect:
- **A (`product_key` alone):** Many order lines sell the same product.
- **B (Dimension-key combo):** Directly contradicted by the premise that two lines can share every dimension key.
- **D (`revenue` alone):** Many order lines can easily have identical revenue amounts.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always declare the **fact table grain first**; do not assume the composite dimension FKs are unique when degenerate dimensions or split line items can occur.
- **Concept Card:** [Card 20](../../../Flashcards/dbms-warehousing/card-20/README.md), [Card 21](../../../Flashcards/dbms-warehousing/card-21/README.md)
- **Navigation:** [← Previous](../q49/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q51/README.md)
