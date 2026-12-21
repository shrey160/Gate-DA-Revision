# Q23: SQL `NULL` & Subqueries — `LEFT JOIN`: `ON` vs `WHERE` (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q23` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../../Flashcards/dbms-warehousing/card-09/README.md) |

## Question
Using the `Customer` and `Orders` tables from [Q15](../q15/README.md): in a `LEFT JOIN` of customers to orders, placing `o.amount > 100` in `ON` retains how many distinct customer IDs; placing it instead in `WHERE` retains how many?

> *Table reminder ([Q15](../q15/README.md)):* `Customer(cid, region)` = `(1, North), (2, North), (3, South), (4, South)`. `Orders(oid, cid, amount)` = `(10, 1, 100), (11, 1, 50), (12, 2, NULL), (13, 3, 200)`.

- **A.** `1` and `4`
- **B.** `4` and `1`
- **C.** `4` and `4`
- **D.** `1` and `1`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B — `4` and `1`**

1. **Predicate in `ON` (`LEFT JOIN Orders o ON o.cid = c.cid AND o.amount > 100`):**
   `ON` restricts which *right-side* rows can match, **before** the outer-join padding occurs. Every left-side `Customer` is still preserved (`NULL`-extended when no order has `amount > 100`):
   - `cid = 1`: `NULL`-extended (100 is not `> 100`, 50 is not `> 100`)
   - `cid = 2`: `NULL`-extended (`NULL > 100` is `UNKNOWN`)
   - `cid = 3`: matches order 13 (`amount = 200`)
   - `cid = 4`: `NULL`-extended (no orders)
   → **`4` distinct customer IDs retained.**

2. **Predicate in `WHERE` (`LEFT JOIN Orders o ON o.cid = c.cid WHERE o.amount > 100`):**
   `WHERE` runs **after** the `LEFT JOIN`. It drops all rows where `o.amount <= 100` (`FALSE`) or `o.amount IS NULL` (`UNKNOWN`), effectively turning the `LEFT JOIN` into an `INNER JOIN`:
   - Only `(cid = 3, oid = 13, amount = 200)` survives.
   → **`1` distinct customer ID retained.**

Why the other options are incorrect:
- **A (`1` and `4`):** Reverses the effect of `ON` vs. `WHERE`.
- **C (`4` and `4`):** Wrongly assumes `WHERE` preserves `NULL`-extended rows.
- **D (`1` and `1`):** Wrongly assumes `ON` drops unmatched left-side rows.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Filtering a right-side column in `ON` keeps all left-side rows; filtering it in `WHERE` (without `IS NULL`) discards `NULL`-extended rows and converts a `LEFT JOIN` into an `INNER JOIN`.
- **Concept Card:** [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../../Flashcards/dbms-warehousing/card-09/README.md)
- **Navigation:** [← Previous](../q22/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q24/README.md)
