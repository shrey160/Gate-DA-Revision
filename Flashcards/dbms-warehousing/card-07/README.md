# Card 07: SQL Execution Pipeline & Duplicates

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M3 — SQL Pipeline, Joins, Grouping, NULL (3VL) & Subqueries |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | [Checkpoint Q5](../checkpoints/README.md#checkpoint-q5) |
| **Cross-Subject Bridges** | Upstream: [Card 04](../card-04/README.md) (RA set semantics) • Downstream: [Card 20](../card-20/README.md) (Fact-to-fact fan-out trap) |

## Front Prompt
What is the logical evaluation order of a SQL query, and what causes join fan-out errors?

## Core Card Content
- **Logical Order:**
  `FROM / JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`
- **`WHERE` vs `HAVING`:** `WHERE` filters individual rows *before* grouping (cannot use aggregates); `HAVING` filters groups *after* grouping.
- **Set operators:** `UNION`, `INTERSECT`, `EXCEPT` remove duplicates; `UNION ALL` preserves them.
- **Fan-out trap:** Joining two independent child tables (e.g., 2 Orders × 3 Tickets = 6 rows per customer) multiplies `SUM(order_amount)` by 3. Aggregate each child to customer grain *before* joining.

> **Exam Trap:** Using `SUM(DISTINCT amount)` does not fix fan-out — it wrongly collapses two legitimate orders of the same amount.

## Deeper Explanation
- **Why column aliases don't work in `WHERE`:** Because `WHERE` executes logically *before* `SELECT`, an alias defined in `SELECT` does not exist yet in `WHERE` (or `GROUP BY`/`HAVING` in strict standard SQL). Conversely, `ORDER BY` executes *after* `SELECT`, so it can reference `SELECT` aliases.
- **Output order without `ORDER BY`:** SQL tables and query results are unordered bags. Without an explicit `ORDER BY`, the engine may return rows in any order.
- **How `UNION` vs `UNION ALL` affects row count:** If $A$ has bag $\{1, 1, 2\}$ (3 rows) and $B$ has $\{1, 3\}$ (2 rows):
  - `A UNION ALL B` → $\{1, 1, 1, 2, 3\}$ (**5 rows**).
  - `A UNION B` → $\{1, 2, 3\}$ (**3 rows**).
- **Fan-out (chasm trap):** Joining `Customer ⋈ Orders ⋈ Tickets` produces a Cartesian product of each customer's orders and tickets. Even `COUNT(o.oid)` gets inflated unless you use `COUNT(DISTINCT o.oid)` or pre-aggregate each child table in a CTE/subquery.

## Simple Worked Example
For `Customer 1`:
- `Orders = {(o1, 100), (o2, 100)}` (true total = **200**)
- `Tickets = {(t1), (t2), (t3)}`

1. **Wrong (direct 3-way join):** Produces $2 \times 3 = 6$ rows → `SUM(amount) = 600` (3× inflated!).
2. **Wrong (`SUM(DISTINCT amount)`):** Collapses the two `100` orders into `100` → undercounts by half!
3. **Correct (pre-aggregate per customer):**
   - `OrderTotals`: `(cid=1, total_amt=200)`
   - `TicketCounts`: `(cid=1, n_tickets=3)`
   - Join on `cid` → `(1, 200, 3)` — exact!

## Practice & Cross-Links
- **Checkpoints:** [Q5](../checkpoints/README.md#checkpoint-q5)
- **Related PYQs:** [Q17](../../../Pyqs/dbms-warehousing/q17/README.md), [Q18](../../../Pyqs/dbms-warehousing/q18/README.md), [Q20](../../../Pyqs/dbms-warehousing/q20/README.md), [Q21](../../../Pyqs/dbms-warehousing/q21/README.md)
- **Navigation:** [← Previous](../card-06/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-08/README.md)
