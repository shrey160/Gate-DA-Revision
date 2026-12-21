# Q38: File Organization — Ordered, Hash & Slotted Pages (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part IV — File Organization, Storage & B+ Tree Indexing |
| **Question ID** | `Q38` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 13 — File Organization & Block Calculations](../../../Flashcards/dbms-warehousing/card-13/README.md), [Card 15 — B+ Tree Splits, Height & Dynamic Hashing](../../../Flashcards/dbms-warehousing/card-15/README.md) |

## Question
Select all correct statements about file organization.

- **A.** Ordered files can support efficient range access
- **B.** Hash organization guarantees a single page read for every lookup
- **C.** Slotted pages help locate variable-length records
- **D.** Page headers never matter in capacity calculations

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

Evaluating each statement:
- **A (True):** Ordered (sequential) files store records sorted by search key, clustering consecutive keys together for fast range scans.
- **B (False):** Hash collisions and overflow chains/buckets can force **more than 1** page read during lookup.
- **C (True):** A slotted page maintains a slot directory of `(offset, length)` entries, allowing variable-length records to move internally during compaction without breaking external record IDs (RIDs).
- **D (False):** When a page header size $H$ is specified, it reduces the usable payload to $B - H$ bytes and directly affects blocking factor calculations.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Hash lookups are $O(1)$ *expected*, not guaranteed 1 page read, because of overflow chains; always subtract page header overhead when given.
- **Concept Card:** [Card 13](../../../Flashcards/dbms-warehousing/card-13/README.md), [Card 15](../../../Flashcards/dbms-warehousing/card-15/README.md)
- **Navigation:** [← Previous](../q37/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q39/README.md)
