# Q22: Merge Sort and Quicksort (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M4 — Merge Sort & Quicksort |
| **Question ID** | `Q22` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 21 — Divide & Conquer Sorts: Merge Sort & Quicksort](../../../Flashcards/python-dsa/card-21/README.md) |

## Question

Merging two nonempty sorted runs of lengths `3` and `4` compares their front keys until one run is exhausted, then copies the leftovers. What is the maximum possible number of front-key comparisons?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `6`

Each comparison outputs exactly **1** element into the merged result. When only **1** element remains across both runs combined, the other run is already empty, so no further comparison is needed—the last element is simply copied.

Therefore, merging sorted runs of lengths $p$ and $q$ takes at most:
$$p + q - 1 = 3 + 4 - 1 = 6 \text{ comparisons}$$

This maximum is attained by interleaved runs such as `[1, 4, 7]` and `[2, 3, 6, 8]`, where the two largest elements (`7` and `8`) are compared last.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Merging two sorted runs of sizes $p$ and $q$ requires at least $\min(p, q)$ and at most $p + q - 1$ comparisons.
- **Concept Card:** [Card 21](../../../Flashcards/python-dsa/card-21/README.md)
- **Navigation:** [← Previous](../q21/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q23/README.md)
