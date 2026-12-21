# Card 22: Concept Hierarchies, OLAP Ops & Summarizability

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M7 — Data Warehousing, Schemas, OLAP Cubes & Measures |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 14 |
| **Related Checkpoint(s)** | [Checkpoint Q14](../checkpoints/README.md#checkpoint-q14) |
| **Cross-Subject Bridges** | Upstream: [Card 21](../card-21/README.md) (Schemas) • Downstream: [Card 23](../card-23/README.md) (Cube Math), [Card 24](../card-24/README.md) (Additive measures) |

## Front Prompt
Define the 5 OLAP operations, ROLAP/MOLAP/HOLAP, and the 3 conditions for safe summarizability.

## Core Card Content
- **Roll-up:** Aggregate upward along a hierarchy (`day → month`) or drop a dimension (to `ALL`).
- **Drill-down:** Reverse of roll-up — navigate to finer detail (requires base facts or finer stored aggregates).
- **Slice:** Fix **1** dimension to a single value (reduces dimensionality by 1).
- **Dice:** Filter on **2+** dimensions to select a subcube.
- **Pivot (Rotate):** Reorient display axes (e.g., swap rows and columns).
- **Storage:**
  - **ROLAP:** relational tables (scalable, SQL-based)
  - **MOLAP:** multidimensional arrays (fast precomputed slicing)
  - **HOLAP:** hybrid (detail in R, aggregates in M)
- **Summarizability:** Safe roll-up requires:
  1. **disjoint** child partitions (no double counting),
  2. **complete** coverage of parent (no missing children), and
  3. an **additive** measure (or appropriate measure type).

> **Exam Trap:** Calendar `week → month` is **not** a strict hierarchy because a week can cross month boundaries.

## Deeper Explanation
- **Roll-up vs. Drill-down direction:**
  - *Roll-up* = climb **up** = **less detail, coarser grain, fewer rows** (e.g., `city → country`, `day → month → quarter → year`).
  - *Drill-down* = step **down** = **more detail, finer grain, more rows** (e.g., `year → quarter → month`). Note: you cannot drill down past the stored grain of the Fact table!
- **Slice vs. Dice:**
  - *Slice* = equality on exactly **1** dimension (e.g., `year = 2026` turns a 3D cube into a 2D sheet).
  - *Dice* = range/set selection on **2 or more** dimensions (e.g., `year IN (2025, 2026) AND region IN ('N', 'S')`).
- **Why summarizability matters:** Violating *disjointness* causes double-counting (e.g., a week straddling March and April counted in both months). Violating *completeness* drops data silently (e.g., unassigned city not rolled up into any region). Violating *additivity* corrupts totals (e.g., summing end-of-day inventory across 30 days).

## Simple Worked Example
Starting from a 3D `SalesCube(time, location, product)` at grain `(month, city, item)`:
- **Roll-up (`city → state`):** Aggregates city sales into state sales.
- **Drill-down (`month → day`):** Moves to daily sales (*only works if daily base facts exist!*).
- **Slice (`time = 'Jan-2026'`):** Returns a 2D `(location, product)` matrix for January 2026.
- **Dice (`location ∈ {'Delhi', 'Mumbai'} AND product ∈ {'Phone', 'Laptop'}`):** Extracts a $2 \times 2 \times T$ subcube.
- **Pivot:** Swaps `location` from rows to columns and `product` from columns to rows — **same data, new view!**

## Practice & Cross-Links
- **Checkpoints:** [Q14](../checkpoints/README.md#checkpoint-q14)
- **Related PYQs:** [Q52](../../../Pyqs/dbms-warehousing/q52/README.md), [Q53](../../../Pyqs/dbms-warehousing/q53/README.md), [Q54](../../../Pyqs/dbms-warehousing/q54/README.md)
- **Navigation:** [← Previous](../card-21/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-23/README.md)
