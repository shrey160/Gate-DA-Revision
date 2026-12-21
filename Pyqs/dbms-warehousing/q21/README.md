# Q21: SQL `NULL` & Subqueries — `UNION ALL` Row Count (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q21` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 07 — SQL Execution Pipeline & Duplicates](../../../Flashcards/dbms-warehousing/card-07/README.md) |

## Question
`A(x)` contains rows `1, 1, 2` and `B(x)` contains rows `1, 3`. How many rows are produced by:

```sql
SELECT x FROM A UNION ALL SELECT x FROM B;
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`5`**

`UNION ALL` performs **bag (multiset) concatenation** without eliminating duplicates:
- `A` contributes 3 rows: `1, 1, 2`
- `B` contributes 2 rows: `1, 3`
- Combined result: `1, 1, 2, 1, 3` → **$3 + 2 = 5$ rows**.

*(Note: plain `UNION` without `ALL` would deduplicate and return only 3 distinct rows: `1, 2, 3`.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `|A UNION ALL B| = |A| + |B|` always — no deduplication occurs.
- **Concept Card:** [Card 07 — SQL Execution Pipeline & Duplicates](../../../Flashcards/dbms-warehousing/card-07/README.md)
- **Navigation:** [← Previous](../q20/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q22/README.md)
