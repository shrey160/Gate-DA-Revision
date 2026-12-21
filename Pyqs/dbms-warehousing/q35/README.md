# Q35: File Organization — Unspanned Blocking Factor (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part IV — File Organization, Storage & B+ Tree Indexing |
| **Question ID** | `Q35` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 13 — File Organization & Block Calculations](../../../Flashcards/dbms-warehousing/card-13/README.md) |

## Question
Usable page payload is 1024 bytes. Each fixed-length unspanned record is 100 bytes, with no other overhead. How many records fit in a page?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`10`**

For fixed-length **unspanned** records (no record can split across two pages), the blocking factor ($bfr$) is:

$$bfr = \left\lfloor \frac{B}{R} \right\rfloor = \left\lfloor \frac{1024}{100} \right\rfloor = \lfloor 10.24 \rfloor = 10$$

10 records use $10 \times 100 = 1000$ bytes; the remaining 24 bytes are internal fragmentation (11 records would require 1100 bytes $> 1024$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unspanned blocking factor always uses **floor** ($\lfloor B / R \rfloor$), never rounding or ceiling.
- **Concept Card:** [Card 13 — File Organization & Block Calculations](../../../Flashcards/dbms-warehousing/card-13/README.md)
- **Navigation:** [← Previous](../q34/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q36/README.md)
