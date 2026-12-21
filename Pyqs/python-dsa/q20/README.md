# Q20: Elementary Sorting (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M3 — Searching (Binary/Linear) & Elementary Sorting |
| **Question ID** | `Q20` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 20 — Quadratic Sorts & Inversions](../../../Flashcards/python-dsa/card-20/README.md) |

## Question

Insertion sort has sorted prefix `[1, 3, 5]` and next key `2` in `[1, 3, 5, 2]`. How many existing prefix elements must shift one position right to insert `2`?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

Compare `key = 2` backward through the sorted prefix `[1, 3, 5]`:
1. `5 > 2` → shift `5` right from index `2` to index `3` (`[1, 3, _, 5]`).
2. `3 > 2` → shift `3` right from index `1` to index `2` (`[1, _, 3, 5]`).
3. `1 <= 2` → stop; `1` stays in place at index `0`.
4. Place `key = 2` into index `1` (`[1, 2, 3, 5]`).

Thus **2** existing prefix elements (`5` and `3`) shift right. (Placing `key = 2` into index `1` is a write, not a shift.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In insertion sort, inserting `key` shifts only those prefix elements **strictly greater** than `key`—equal elements do not shift (preserving stability).
- **Concept Card:** [Card 20](../../../Flashcards/python-dsa/card-20/README.md)
- **Navigation:** [← Previous](../q19/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q21/README.md)
