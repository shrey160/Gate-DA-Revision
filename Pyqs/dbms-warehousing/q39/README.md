# Q39: Indexing (B+ Trees) — Internal Node Order `p` (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part IV — File Organization, Storage & B+ Tree Indexing |
| **Question ID** | `Q39` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 14 — Index Classification & B+ Tree Order Formulas](../../../Flashcards/dbms-warehousing/card-14/README.md) |

## Question
An internal B+ tree node has $p$ child pointers of 8 bytes and $p - 1$ separator keys of 8 bytes. Usable payload is 256 bytes with no other overhead. What is the maximum $p$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`16`**

Set up the internal B+ tree node capacity inequality:
$$p \cdot P + (p - 1) \cdot K \le B$$

Substitute $P = 8$, $K = 8$, $B = 256$:
$$8p + 8(p - 1) \le 256$$
$$16p - 8 \le 256$$
$$16p \le 264$$
$$p \le 16.5$$

Taking the floor gives the maximum integer order:
$$p = 16$$

*(Check: $16 \times 8 + 15 \times 8 = 128 + 120 = 248 \le 256$ ✓; for $p=17$: $17 \times 8 + 16 \times 8 = 264 > 256$ ✗.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Internal B+ tree nodes store **only** block (child) pointers and keys: $p \cdot P_{\text{block}} + (p - 1) \cdot K \le B$ — no record pointers!
- **Concept Card:** [Card 14 — Index Classification & B+ Tree Order Formulas](../../../Flashcards/dbms-warehousing/card-14/README.md)
- **Navigation:** [← Previous](../q38/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q40/README.md)
