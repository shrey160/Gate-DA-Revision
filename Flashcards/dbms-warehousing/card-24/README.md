# Card 24: Measure Categorization & Mergeable Computation

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M7 — Data Warehousing, Schemas, OLAP Cubes & Measures |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 15 |
| **Related Checkpoint(s)** | [Checkpoint Q15](../checkpoints/README.md#checkpoint-q15), [Checkpoint Q16](../checkpoints/README.md#checkpoint-q16) |
| **Cross-Subject Bridges** | Upstream: [Maths — Prob/Stats](../../maths/README.md) (Mean, Population vs Sample Variance) • Downstream: Distributed/OLAP roll-ups |

## Front Prompt
Contrast Distributive, Algebraic, and Holistic measures vs Additive, Semi-Additive, and Non-Additive measures.

## Core Card Content
- **Distributive:** Computed by combining partial results directly: `SUM`, `COUNT` (merged via `SUM`), `MIN`, `MAX`.
- **Algebraic:** Computed from a fixed-size tuple of distributive stats: `AVG = S / n`; Variance from $(n, S, Q)$ where $Q = \sum x_i^2$.
- **Holistic:** No constant-size mergeable summary exists: `MEDIAN`, `MODE`, `RANK`, exact `COUNT(DISTINCT)`.
- **Additivity (separate axis!):**
  - **Additive:** Revenue (sum across *all* dimensions).
  - **Semi-additive:** Inventory / Account Balance (sum across stores/accounts, **not** across time).
  - **Non-additive:** Unit price, Ratios, Avg (recompute from summed numerator & denominator).
- **Variance Formulas (from $(n, S, Q)$):**
  $$\sigma^2 = \frac{Q}{n} - \left(\frac{S}{n}\right)^2 \qquad\Big|\qquad s^2 = \frac{Q - S^2 / n}{n - 1}$$

> **Exam Trap:** Never average group averages (use weighted mean $\dfrac{\sum n_i \mu_i}{\sum n_i}$) and never average group medians.

## Deeper Explanation
- **Two independent classification axes!** Do *not* treat "Algebraic" as a synonym for "Non-additive" or "Distributive" as "Additive":
  - `End-of-Day Inventory` is **Distributive** across stores on a fixed day (`SUM`), yet **Semi-additive** (cannot be summed across days!).
  - `SUM(revenue)` is **Distributive** AND **Additive**.
  - `AVG(price)` is **Algebraic** (fixed summary `(S, n)`) AND **Non-additive** (you cannot sum group averages!).
  - `COUNT(DISTINCT user_id)` is **Holistic** (two regions may share the same customer, so summing local counts double-counts overlaps!) AND **Non-additive**.
- **Mergeable parallel variance:** Partition data into disjoint chunks $A$ and $B$, keeping only the 3 distributive scalars $(n, S, Q)$ per chunk:
  $$n = n_A + n_B, \quad S = S_A + S_B, \quad Q = Q_A + Q_B$$
  Then plug $(n, S, Q)$ into $\sigma^2$ or $s^2$! (Watch the denominator: $n$ for population variance $\sigma^2$, $n - 1$ for sample variance $s^2$!)
- **Note on `COUNT`:** Merging partial `COUNT` results uses `SUM`, **not** `COUNT` of counts!

## Simple Worked Example
Merge two disjoint partitions: $A = \{2, 4\}$ and $B = \{6, 8, 10\}$.
- Partition $A$: $n_A = 2$, $S_A = 6$, $Q_A = 4 + 16 = 20$ ($\mu_A = 3$).
- Partition $B$: $n_B = 3$, $S_B = 24$, $Q_B = 36 + 64 + 100 = 200$ ($\mu_B = 8$).
- **Merged summary:** $n = 5$, $S = 30$, $Q = 220$.
- **Combined mean:** $\mu = S / n = 30 / 5 = \mathbf{6}$ *(equals weighted mean $(2\cdot 3 + 3\cdot 8)/5 = 6$, NOT $(3+8)/2 = 5.5$!)*.
- **Population variance:** $\sigma^2 = 220/5 - 6^2 = 44 - 36 = \mathbf{8}$.
- **Sample variance:** $s^2 = (220 - 30^2/5) / 4 = (220 - 180) / 4 = \mathbf{10}$.

## Practice & Cross-Links
- **Checkpoints:** [Q15](../checkpoints/README.md#checkpoint-q15), [Q16](../checkpoints/README.md#checkpoint-q16)
- **Related PYQs:** [Q55](../../../Pyqs/dbms-warehousing/q55/README.md), [Q56](../../../Pyqs/dbms-warehousing/q56/README.md)
- **Navigation:** [← Previous](../card-23/README.md) • [All DBMS Cards](../README.md)
