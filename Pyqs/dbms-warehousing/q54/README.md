# Q54: Cubes & Hierarchies — Roll-up OLAP Operation (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q54` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 22 — Concept Hierarchies, OLAP Ops & Summarizability](../../../Flashcards/dbms-warehousing/card-22/README.md), [Card 23 — Data Cube Math: Cuboids vs Cells & SQL CUBE/ROLLUP](../../../Flashcards/dbms-warehousing/card-23/README.md) |

## Question
A query changes daily sales totals into monthly sales totals using a valid day-to-month hierarchy. Which OLAP operation is this?

- **A.** Roll-up
- **B.** Drill-down
- **C.** Slice
- **D.** Pivot

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A — Roll-up**

Moving **up** a concept hierarchy (`day -> month`) or dropping a dimension increases the level of aggregation — that is a **Roll-up** (also called *drill-up*).

Why the other options are incorrect:
- **B (Drill-down):** Moves in the *opposite* direction — to finer detail (`month -> day`) or adds a dimension.
- **C (Slice):** Fixes a single value on one dimension (producing a subcube of lower dimensionality).
- **D (Pivot / Rotate):** Rotates the cube axes to provide an alternative presentation view without changing aggregation granularity.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** **Roll-up** = coarser summary (climb hierarchy or remove dimension); **Drill-down** = finer detail (descend hierarchy or add dimension).
- **Concept Card:** [Card 22](../../../Flashcards/dbms-warehousing/card-22/README.md), [Card 23](../../../Flashcards/dbms-warehousing/card-23/README.md)
- **Navigation:** [← Previous](../q53/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q55/README.md)
