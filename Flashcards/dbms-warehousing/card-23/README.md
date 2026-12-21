# Card 23: Data Cube Math: Cuboids vs Cells & SQL CUBE/ROLLUP

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M7 — Data Warehousing, Schemas, OLAP Cubes & Measures |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 14 |
| **Related Checkpoint(s)** | [Checkpoint Q14](../checkpoints/README.md#checkpoint-q14) |
| **Cross-Subject Bridges** | Upstream: [Card 22](../card-22/README.md) (Concept Hierarchies) • Downstream: [Card 24](../card-24/README.md) (Measure Aggregation) |

## Front Prompt
Distinguish cuboid count from cell count (with and without hierarchies), and compare SQL `CUBE` vs `ROLLUP`.

## Core Card Content
- **Flat $d$ dims (detail or `ALL`):**
  - Cuboids $= 2^d$
  - Base cells $= \prod_i c_i$
  - Full dense cells $= \prod_i (c_i + 1)$
- **With hierarchies ($L_i$ levels excl. `ALL`):**
  $$\text{Total Cuboids} = \prod_i (L_i + 1)$$
- **Base cuboid:** Finest detail ($d$-D). **Apex cuboid:** Coarsest grand total ($0$-D, all dims = `ALL`).
- **SQL `CUBE(a, b, c)`:** Generates all $2^3 = 8$ grouping subsets.
- **SQL `ROLLUP(a, b, c)`:** Generates $3 + 1 = 4$ hierarchical prefixes: `(a,b,c)`, `(a,b)`, `(a)`, `()`.

> **Exam Trap:** Never use $2^d$ when dimensions have multi-level hierarchies. Use SQL `GROUPING(col)` to tell subtotal `NULL` markers apart from real `NULL` data.

## Deeper Explanation
- **Cuboids vs. Cells (never confuse these two!):**
  - A **cuboid** is a *grouping combination* (a `GROUP BY` clause in the lattice), e.g., `(store, product)` or `(store)` or `()`. Its count depends only on the number of dimensions $d$ and hierarchy depths $L_i$ — **not** on dimension cardinalities $c_i$!
  - A **cell** is a single *row/bucket* inside a cuboid. Including `ALL` adds `1` extra value to every flat dimension, so the dense total across **all** $2^d$ cuboids is simply $\prod_i (c_i + 1)$!
- **Why $\prod_i (c_i + 1)$ counts every cell in every cuboid simultaneously:** Each dimension $i$ picks either one of its $c_i$ detail values OR `ALL`. By the product rule, picking detail on a subset $S$ and `ALL` on its complement $S^c$ automatically enumerates every cell of cuboid $S$.
- **`CUBE` vs. `ROLLUP` order sensitivity:**
  - `CUBE(a, b, c)` is symmetric (produces all $2^3 = 8$ subsets).
  - `ROLLUP(a, b, c)` is **order-dependent**: it drops attributes right-to-left (`(a,b,c) → (a,b) → (a) → ()`). Put the coarsest level *first* (`ROLLUP(year, month, day)`).
- **SQL `GROUPING(col)`:** Returns `1` if `col` is `NULL` because it represents an aggregated subtotal (`ALL`), and `0` if it is a genuine value (including a genuine `NULL` in the source table!).

## Simple Worked Example
2 flat dimensions: `Region` ($c_1 = 2$: N, S) and `Product` ($c_2 = 3$: A, B, C):
- **Cuboids:** $2^2 = \mathbf{4}$:
  - 2-D Base `(Region, Product)`: $2 \times 3 = 6$ cells
  - 1-D `(Region)`: $2$ cells
  - 1-D `(Product)`: $3$ cells
  - 0-D Apex `()`: $1$ grand-total cell
- **Sum of dense cells across all 4 cuboids:** $6 + 2 + 3 + 1 = \mathbf{12}$.
- **Formula check:** $(2 + 1)(3 + 1) = 3 \times 4 = \mathbf{12}$. ✓
- If instead `Time` had 4 levels (`day → month → quarter → year`, excl. `ALL`) and `Location` had 3 levels (`city → state → country`, excl. `ALL`):
  - Total cuboids $= (4 + 1)(3 + 1) = 5 \times 4 = \mathbf{20}$ (NOT $2^2 = 4$!).

## Practice & Cross-Links
- **Checkpoints:** [Q14](../checkpoints/README.md#checkpoint-q14)
- **Related PYQs:** [Q52](../../../Pyqs/dbms-warehousing/q52/README.md), [Q53](../../../Pyqs/dbms-warehousing/q53/README.md), [Q54](../../../Pyqs/dbms-warehousing/q54/README.md)
- **Navigation:** [← Previous](../card-22/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-24/README.md)
