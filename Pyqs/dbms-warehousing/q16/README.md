# Q16: SQL Joins & Grouping — `LEFT JOIN` with `COUNT(col)` (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q16` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../../Flashcards/dbms-warehousing/card-08/README.md) |

## Question
Using the same `Customer` and `Orders` tables from [Q15](../q15/README.md), what scalar does this query return?

> *Table reminder ([Q15](../q15/README.md)):* `Customer(cid, region)` = `(1, North), (2, North), (3, South), (4, South)`. `Orders(oid, cid, amount)` = `(10, 1, 100), (11, 1, 50), (12, 2, NULL), (13, 3, 200)`.

```sql
SELECT COUNT(o.amount) FROM Customer c LEFT JOIN Orders o ON o.cid = c.cid;
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`3`**

From the 5 rows produced by `Customer c LEFT JOIN Orders o ON o.cid = c.cid` (see [Q15](../q15/README.md)):

| `c.cid` | `o.oid` | `o.amount` | Counted by `COUNT(o.amount)`? |
| :---: | :---: | :---: | :---: |
| 1 | 10 | 100 | Yes |
| 1 | 11 | 50 | Yes |
| 2 | 12 | `NULL` | No |
| 3 | 13 | 200 | Yes |
| 4 | `NULL` | `NULL` | No |

`COUNT(col)` **ignores `NULL` values**. Only the 3 rows with non-`NULL` `o.amount` (`100`, `50`, `200`) are counted — both order 12's `NULL` amount and customer 4's `NULL`-extended row are excluded.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `COUNT(o.amount)` skips both `NULL`-extended rows from `LEFT JOIN` and actual rows where `o.amount IS NULL`.
- **Concept Card:** [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../../Flashcards/dbms-warehousing/card-08/README.md)
- **Navigation:** [← Previous](../q15/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q17/README.md)
