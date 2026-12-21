# Card 09: LEFT JOIN Placement, NOT IN & Universal SQL

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M3 — SQL Pipeline, Joins, Grouping, NULL (3VL) & Subqueries |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q5](../checkpoints/README.md#checkpoint-q5), [Checkpoint Q6](../checkpoints/README.md#checkpoint-q6) |
| **Cross-Subject Bridges** | Upstream: [Card 05](../card-05/README.md) (Division), [Card 06](../card-06/README.md) (TRC `¬∃r ¬∃t`), [Card 08](../card-08/README.md) (3VL) |

## Front Prompt
Why is `NOT IN` dangerous with `NULL`s, how does `ON` vs `WHERE` differ on `LEFT JOIN`, and how do you code "for all" in SQL?

## Core Card Content
- **`NOT IN` trap:** `x NOT IN (1, NULL)` expands to `x <> 1 AND x <> NULL`. For `x = 2`, that is `TRUE AND UNKNOWN = UNKNOWN` → row is rejected! Use correlated **`NOT EXISTS`** instead.
- **`LEFT JOIN` filter:** Putting `o.amount > 100` in `ON` keeps all left-table customers (`NULL`-extending non-matches); putting it in `WHERE` drops `NULL`-extended rows and turns it into an `INNER JOIN`.
- **Universal "all required" SQL:** Double `NOT EXISTS` — select students where `NOT EXISTS` a required course for which `NOT EXISTS` a matching `Takes` row.

> **Exam Trap:** `NOT IN` returns `0` rows whenever the subquery result contains even a single `NULL`.

## Deeper Explanation
- **Contrast `IN` vs `NOT IN` with `NULL`:**
  - `x IN (1, NULL)` expands to `x = 1 OR x = NULL`. For `x = 1`, `TRUE OR UNKNOWN = TRUE` (**still returns `1`**!). For `x = 2`, `FALSE OR UNKNOWN = UNKNOWN` (dropped).
  - `x NOT IN (1, NULL)` expands to `x <> 1 AND x <> NULL`. For `x = 1`, `FALSE AND UNKNOWN = FALSE`. For `x = 2`, `TRUE AND UNKNOWN = UNKNOWN`. **Neither evaluates to `TRUE`**, so `0` rows are returned!
  - *(Exception: If the subquery returns an **empty set**, `NOT IN (∅)` is `TRUE` for all rows!)*
- **Why `WHERE` destroys `LEFT JOIN`:** Logically, `LEFT JOIN ... ON ...` runs first and pads unmatched left rows with `NULL` for all right columns. A subsequent `WHERE o.amount > 100` tests `NULL > 100` (`UNKNOWN`) on every padded row and drops it. Note that `WHERE o.oid IS NULL` is the *intentional* anti-join pattern to find unmatched left rows.
- **SQL translation of Relational Division:**
  ```sql
  SELECT s.sid
  FROM Student s
  WHERE NOT EXISTS (
      SELECT 1 FROM Required r
      WHERE NOT EXISTS (
          SELECT 1 FROM Takes t
          WHERE t.sid = s.sid AND t.cid = r.cid
      )
  );
  ```
  This naturally returns all students when `Required` is empty (vacuous truth).

## Simple Worked Example
`Customer(cid) = {1, 2, 3}`, `Orders(oid, cid, amt) = {(10, 1, 50), (11, 2, 200)}`.
1. **`ON` placement:**
   ```sql
   SELECT c.cid, o.amt FROM Customer c
   LEFT JOIN Orders o ON o.cid = c.cid AND o.amt > 100;
   ```
   Output: **`(1, NULL), (2, 200), (3, NULL)`** — all **3** distinct customers retained!
2. **`WHERE` placement:**
   ```sql
   SELECT c.cid, o.amt FROM Customer c
   LEFT JOIN Orders o ON o.cid = c.cid
   WHERE o.amt > 100;
   ```
   Output: **`(2, 200)`** — only **1** customer retained!

## Practice & Cross-Links
- **Checkpoints:** [Q5](../checkpoints/README.md#checkpoint-q5), [Q6](../checkpoints/README.md#checkpoint-q6)
- **Related PYQs:** [Q14](../../../Pyqs/dbms-warehousing/q14/README.md), [Q19](../../../Pyqs/dbms-warehousing/q19/README.md), [Q22](../../../Pyqs/dbms-warehousing/q22/README.md), [Q23](../../../Pyqs/dbms-warehousing/q23/README.md)
- **Navigation:** [← Previous](../card-08/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-10/README.md)
