# Q17: SQL Joins & Grouping — `INNER JOIN`, `WHERE` & `SUM` (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q17` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 07 — SQL Execution Pipeline & Duplicates](../../../Flashcards/dbms-warehousing/card-07/README.md), [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../../Flashcards/dbms-warehousing/card-08/README.md) |

## Question
Using the same `Customer` and `Orders` tables from [Q15](../q15/README.md), what total does this query return?

> *Table reminder ([Q15](../q15/README.md)):* `Customer(cid, region)` = `(1, North), (2, North), (3, South), (4, South)`. `Orders(oid, cid, amount)` = `(10, 1, 100), (11, 1, 50), (12, 2, NULL), (13, 3, 200)`.

```sql
SELECT SUM(o.amount) FROM Customer c JOIN Orders o ON o.cid = c.cid WHERE c.region = 'North';
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`150`**

Trace the SQL execution pipeline:
1. **`FROM / JOIN`:** Inner-join `Customer` and `Orders` on `o.cid = c.cid` → produces 4 matched rows: orders 10, 11, 12, 13.
2. **`WHERE`:** Keep only `c.region = 'North'` (`cid` in `{1, 2}`):
   - `(cid=1, oid=10, amount=100)`
   - `(cid=1, oid=11, amount=50)`
   - `(cid=2, oid=12, amount=NULL)`
3. **`SUM(o.amount)`:** `SUM` ignores `NULL` values:
   $$100 + 50 = 150$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `SUM(col)` ignores `NULL`s as long as at least one non-`NULL` value exists (if all values are `NULL` or the group is empty, `SUM` returns `NULL`).
- **Concept Card:** [Card 07](../../../Flashcards/dbms-warehousing/card-07/README.md), [Card 08](../../../Flashcards/dbms-warehousing/card-08/README.md)
- **Navigation:** [← Previous](../q16/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q18/README.md)
