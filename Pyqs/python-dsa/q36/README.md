# Q36: Hashing (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M6 — Trees, Binary Search Trees (BSTs) & Hashing |
| **Question ID** | `Q36` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 15 — Open Addressing & Expected Probe Formulas](../../../Flashcards/python-dsa/card-15/README.md) |

## Question

An initially empty hash table has slots `0` through `6`, $h(k) = k \bmod 7$, and linear probing $(h(k) + i) \bmod 7$ for $i = 0, 1, \ldots$. Insert `10, 17, 24` in order. Which slot stores `24`?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `5`

Compute the initial hash slot $h(k) = k \bmod 7$ for each key:
- $h(10) = 10 \bmod 7 = 3$
- $h(17) = 17 \bmod 7 = 3$
- $h(24) = 24 \bmod 7 = 3$

All three keys collide at slot `3`! Trace linear probing:
1. Insert `10`: probe $i = 0 \to (3 + 0) \bmod 7 = 3$ (empty) $\implies$ store `10` at slot **`3`**.
2. Insert `17`: probe $i = 0 \to 3$ (occupied); $i = 1 \to (3 + 1) \bmod 7 = 4$ (empty) $\implies$ store `17` at slot **`4`**.
3. Insert `24`: probe $i = 0 \to 3$ (occupied); $i = 1 \to 4$ (occupied); $i = 2 \to (3 + 2) \bmod 7 = 5$ (empty) $\implies$ store `24` at slot **`5`**.

Thus `24` is stored in slot **`5`**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Linear probing suffers from primary clustering—consecutive colliding keys form contiguous occupied blocks extending forward modulo $m$.
- **Concept Card:** [Card 15](../../../Flashcards/python-dsa/card-15/README.md)
- **Navigation:** [← Previous](../q35/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q37/README.md)
