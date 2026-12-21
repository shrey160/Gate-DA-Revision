# Q24: Merge Sort and Quicksort (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M4 — Merge Sort & Quicksort |
| **Question ID** | `Q24` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 21 — Divide & Conquer Sorts: Merge Sort & Quicksort](../../../Flashcards/python-dsa/card-21/README.md) |

## Question

Lomuto quicksort uses the last item as pivot and compares every other item in that subarray once with the pivot. On eight distinct ascending items, how many pivot comparisons occur in total? Ignore base cases of size at most one.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `28`

On strictly ascending input, the last element is always the **maximum** in its subarray. Lomuto partition places the pivot at the very end, producing worst-case lopsided splits of sizes $(n - 1, 0)$ at every step:

| Subarray Size | Non-pivot Comparisons |
| :---: | :---: |
| `8` | `7` |
| `7` | `6` |
| `6` | `5` |
| `5` | `4` |
| `4` | `3` |
| `3` | `2` |
| `2` | `1` |

Total pivot comparisons:
$$7 + 6 + 5 + 4 + 3 + 2 + 1 = \frac{7 \times 8}{2} = 28$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Already-sorted input triggers Quicksort's **worst case** when using the last element as pivot, giving $\frac{n(n-1)}{2} = \Theta(n^2)$ comparisons.
- **Concept Card:** [Card 21](../../../Flashcards/python-dsa/card-21/README.md)
- **Navigation:** [← Previous](../q23/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q25/README.md)
