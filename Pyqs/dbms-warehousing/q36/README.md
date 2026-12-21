# Q36: File Organization — Minimum Data Pages Needed (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part IV — File Organization, Storage & B+ Tree Indexing |
| **Question ID** | `Q36` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 13 — File Organization & Block Calculations](../../../Flashcards/dbms-warehousing/card-13/README.md) |

## Question
There are 205 fixed-length unspanned records of 100 bytes. Page payload is 1024 bytes with no overhead. What is the minimum number of data pages?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`21`**

1. **Blocking factor per page:**
   $$bfr = \left\lfloor \frac{1024}{100} \right\rfloor = 10 \text{ records/page}$$
2. **Minimum number of data pages:**
   $$b = \left\lceil \frac{r}{bfr} \right\rceil = \left\lceil \frac{205}{10} \right\rceil = \lceil 20.5 \rceil = 21 \text{ pages}$$

Pages 1–20 hold 10 records each (200 records), and page 21 holds the remaining 5 records.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always take `floor` for records-per-page first, then `ceil` for total pages: $b = \lceil r / \lfloor B / R \rfloor \rceil$ (never $\lceil rR / B \rceil$).
- **Concept Card:** [Card 13 — File Organization & Block Calculations](../../../Flashcards/dbms-warehousing/card-13/README.md)
- **Navigation:** [← Previous](../q35/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q37/README.md)
