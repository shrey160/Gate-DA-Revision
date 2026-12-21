# Q41: Indexing (B+ Trees) — Equality Search Page Reads (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part IV — File Organization, Storage & B+ Tree Indexing |
| **Question ID** | `Q41` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 15 — B+ Tree Splits, Height & Dynamic Hashing](../../../Flashcards/dbms-warehousing/card-15/README.md) |

## Question
A B+ tree has two index levels: root and leaf. An uncached equality search reads one page at each index level and then fetches one separate data page. What is the total number of page reads?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`3`**

Count every uncached disk page read along the search path:
1. Root index page: **1** read
2. Leaf index page: **1** read
3. Separate data page containing the record: **1** read

$$\text{Total page reads} = 1 + 1 + 1 = 3$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always check whether a B+ tree question asks for **index page reads only** (`h`) or **total reads including the data page** (`h + 1`).
- **Concept Card:** [Card 15 — B+ Tree Splits, Height & Dynamic Hashing](../../../Flashcards/dbms-warehousing/card-15/README.md)
- **Navigation:** [← Previous](../q40/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q42/README.md)
