# Q40: Indexing (B+ Trees) — Fully Packed Leaf Pages (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part IV — File Organization, Storage & B+ Tree Indexing |
| **Question ID** | `Q40` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 14 — Index Classification & B+ Tree Order Formulas](../../../Flashcards/dbms-warehousing/card-14/README.md) |

## Question
A dense leaf entry uses an 8-byte key and an 8-byte record pointer. Leaf payload is 256 bytes. Ignoring occupancy restrictions and all other overhead, how many fully packed leaf pages are needed for 40 entries?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`3`**

1. **Size of each leaf entry:**
   $$K + P_{\text{record}} = 8 + 8 = 16 \text{ bytes}$$
2. **Entries per leaf page:**
   $$\left\lfloor \frac{256}{16} \right\rfloor = 16 \text{ entries/leaf}$$
3. **Leaf pages needed for 40 entries:**
   $$\left\lceil \frac{40}{16} \right\rceil = \lceil 2.5 \rceil = 3 \text{ leaf pages}$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** If a leaf node includes a *next-leaf* sibling pointer $P_{\text{next}}$, subtract it from $B$ before dividing: $p_{\text{leaf}} \cdot (K + P_{\text{rec}}) + P_{\text{next}} \le B$. Here, no other overhead is given.
- **Concept Card:** [Card 14 — Index Classification & B+ Tree Order Formulas](../../../Flashcards/dbms-warehousing/card-14/README.md)
- **Navigation:** [← Previous](../q39/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q41/README.md)
