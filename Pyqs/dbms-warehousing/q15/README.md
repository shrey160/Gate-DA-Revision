# Q15: SQL Joins & Grouping — `LEFT JOIN` with `COUNT(*)` (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q15` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../../Flashcards/dbms-warehousing/card-08/README.md) |

## Question
`Customer(cid, region)` has `(1, North)`, `(2, North)`, `(3, South)`, `(4, South)`.
`Orders(oid, cid, amount)` has `(10, 1, 100)`, `(11, 1, 50)`, `(12, 2, NULL)`, `(13, 3, 200)`.
IDs are unique & non-`NULL`. What scalar does this query return?

```sql
SELECT COUNT(*) FROM Customer c LEFT JOIN Orders o ON o.cid = c.cid;
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`5`**

Trace the `LEFT JOIN` row by row:

| `c.cid` | `c.region` | `o.oid` | `o.amount` | Notes |
| :---: | :---: | :---: | :---: | :--- |
| 1 | North | 10 | 100 | Matched |
| 1 | North | 11 | 50 | Matched |
| 2 | North | 12 | `NULL` | Matched (order exists) |
| 3 | South | 13 | 200 | Matched |
| 4 | South | `NULL` | `NULL` | `NULL`-extended (no order) |

- Customers 1, 2, 3 produce `2`, `1`, `1` matched rows respectively.
- Customer 4 contributes `1` `NULL`-extended row.
- `COUNT(*)` counts **every row** regardless of `NULL` values:
  $$2 + 1 + 1 + 1 = 5$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `COUNT(*)` counts all output rows including `NULL`-extended rows from `LEFT JOIN`, unlike `COUNT(col)` which skips `NULL` values.
- **Concept Card:** [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../../Flashcards/dbms-warehousing/card-08/README.md)
- **Navigation:** [← Previous](../q14/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q16/README.md)
