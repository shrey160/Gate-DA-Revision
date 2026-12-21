# Q56: Warehouse Measures — Distributive, Algebraic & Holistic (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q56` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 24 — Measure Categorization & Mergeable Computation](../../../Flashcards/dbms-warehousing/card-24/README.md) |

## Question
Use standard exact aggregate classification over an unrestricted value domain. Select all correct statements.

- **A.** `SUM` is distributive over disjoint partitions
- **B.** `AVG` is algebraic using sum and non-`NULL` count
- **C.** The global median always equals the mean of local medians
- **D.** Per-region distinct customer counts cannot generally be summed to obtain a global distinct count

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

Recall the three OLAP aggregate measure classes:
1. **Distributive:** Can be computed directly from sub-aggregate values of the same function (`SUM`, `COUNT`, `MIN`, `MAX`).
2. **Algebraic:** Can be computed using a **bounded** (fixed-size) tuple of distributive sub-aggregates (`AVG` via `(SUM, COUNT)`, standard deviation/variance via `(sum, sum_sq, count)`).
3. **Holistic:** Has **no constant-size** summary sufficient for exact merging (`MEDIAN`, `MODE`, `COUNT(DISTINCT)`).

Evaluating each statement:
- **A (True):** $\text{SUM}(A \cup B) = \text{SUM}(A) + \text{SUM}(B)$ for disjoint $A, B$.
- **B (True):** `AVG` is algebraic with fixed state `(SUM, COUNT)`.
- **C (False):** `MEDIAN` is holistic — knowing only local medians is insufficient to determine the global median (and their mean is generally not equal to it).
- **D (True):** `COUNT(DISTINCT)` is holistic — customers who shop in multiple regions would be double-counted if regional distinct counts were summed.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** **Distributive:** `SUM`/`COUNT`/`MIN`/`MAX`; **Algebraic:** `AVG`/`VAR`/`STDDEV`; **Holistic:** `MEDIAN`/`MODE`/`COUNT(DISTINCT)`.
- **Concept Card:** [Card 24 — Measure Categorization & Mergeable Computation](../../../Flashcards/dbms-warehousing/card-24/README.md)
- **Navigation:** [← Previous](../q55/README.md) • [All DBMS PYQs](../README.md)
