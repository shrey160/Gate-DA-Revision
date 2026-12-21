# Q22: SQL `NULL` & Subqueries — Anti-Join via `NOT EXISTS` (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q22` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../../Flashcards/dbms-warehousing/card-09/README.md) |

## Question
Using the `Customer` and `Orders` tables from [Q15](../q15/README.md), how many `Customer` rows satisfy this query?

> *Table reminder ([Q15](../q15/README.md)):* `Customer(cid, region)` = `(1, North), (2, North), (3, South), (4, South)`. `Orders(oid, cid, amount)` = `(10, 1, 100), (11, 1, 50), (12, 2, NULL), (13, 3, 200)`.

```sql
SELECT c.cid FROM Customer c
WHERE NOT EXISTS (SELECT 1 FROM Orders o WHERE o.cid = c.cid);
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`1`**

Check each customer for matching rows in `Orders`:
- `cid = 1`: matches orders 10 and 11 → `NOT EXISTS` is `FALSE`.
- `cid = 2`: matches order 12 → `NOT EXISTS` is `FALSE`. *(Even though `amount` is `NULL`, the order row itself exists!)*
- `cid = 3`: matches order 13 → `NOT EXISTS` is `FALSE`.
- `cid = 4`: **no** matching row in `Orders` → `NOT EXISTS` is `TRUE`.

Only **1** customer row (`cid = 4`) is returned.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `SELECT 1` inside `NOT EXISTS` checks row existence, not column non-nullness — Customer 2 still has an order row despite `amount = NULL`.
- **Concept Card:** [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../../Flashcards/dbms-warehousing/card-09/README.md)
- **Navigation:** [← Previous](../q21/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q23/README.md)
