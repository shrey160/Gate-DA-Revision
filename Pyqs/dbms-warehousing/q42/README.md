# Q42: Indexing (B+ Trees) — B+ Tree vs. Hash Index Workload (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part IV — File Organization, Storage & B+ Tree Indexing |
| **Question ID** | `Q42` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 14 — Index Classification & B+ Tree Order Formulas](../../../Flashcards/dbms-warehousing/card-14/README.md), [Card 15 — B+ Tree Splits, Height & Dynamic Hashing](../../../Flashcards/dbms-warehousing/card-15/README.md) |

## Question
Which workload is ordinarily better supported by a B+ tree than by a plain hash index on the same key?

- **A.** Equality lookup is impossible with a B+ tree
- **B.** Retrieving keys between two ordered bounds
- **C.** Looking up one exact key is impossible with hashing
- **D.** Hash indexes always keep all keys globally sorted

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B — Retrieving keys between two ordered bounds**

B+ tree leaf nodes store keys in **sorted order** and are linked sequentially as a doubly/singly linked list. For a range query (`BETWEEN low AND high`), the engine traverses root → leaf for `low` and simply scans leaf pointers until `high`.

In contrast, a plain hash index scatters keys across buckets via a hash function that destroys key ordering, forcing a full scan for range queries.

Why the other options are incorrect:
- **A (False):** B+ trees handle equality lookups efficiently in $O(\log_p N)$ I/Os.
- **C (False):** Exact equality lookup is the *primary strength* of hash indexes ($O(1)$ expected).
- **D (False):** Hash functions intentionally pseudo-randomize placement and do **not** preserve global sort order.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use **hash indexes** for exact equality only; use **B+ trees** for range queries, prefix matches, `ORDER BY`, and balanced equality lookups.
- **Concept Card:** [Card 14](../../../Flashcards/dbms-warehousing/card-14/README.md), [Card 15](../../../Flashcards/dbms-warehousing/card-15/README.md)
- **Navigation:** [← Previous](../q41/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q43/README.md)
