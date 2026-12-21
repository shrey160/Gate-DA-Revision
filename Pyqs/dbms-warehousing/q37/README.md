# Q37: File Organization — Heap Unsuccessful Lookup Cost (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part IV — File Organization, Storage & B+ Tree Indexing |
| **Question ID** | `Q37` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 13 — File Organization & Block Calculations](../../../Flashcards/dbms-warehousing/card-13/README.md) |

## Question
An unordered heap has $b$ data pages and no useful index. For an unsuccessful equality lookup, what is the worst-case number of data page reads if nothing is cached?

- **A.** Always 1
- **B.** Exactly $\log_2(b)$
- **C.** Always 0
- **D.** $b$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **D — $b$**

In an **unordered heap file** with no index, records can reside in any page. To prove conclusively that a search key is **absent** (unsuccessful lookup), the DBMS must scan **all $b$ data pages**.

Why the other options are incorrect:
- **A (Always 1):** Would only hold for a collision-free hash lookup.
- **B ($\log_2 b$):** Binary search requires a *sorted (ordered)* file.
- **C (Always 0):** Impossible when nothing is cached and $b \ge 1$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** On an unordered heap of $b$ pages: average *successful* search $\approx b/2$ reads; *unsuccessful* search (and worst-case successful) $= b$ reads.
- **Concept Card:** [Card 13 — File Organization & Block Calculations](../../../Flashcards/dbms-warehousing/card-13/README.md)
- **Navigation:** [← Previous](../q36/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q38/README.md)
