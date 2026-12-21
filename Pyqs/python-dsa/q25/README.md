# Q25: Merge Sort and Quicksort (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M4 — Merge Sort & Quicksort |
| **Question ID** | `Q25` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 21 — Divide & Conquer Sorts: Merge Sort & Quicksort](../../../Flashcards/python-dsa/card-21/README.md) |

## Question

Which statements about ordinary two-way partition quicksort are correct?

- **A.** Uniform random pivot choices give expected $O(n \log n)$ time on distinct keys.
- **B.** Standard in-place partition quicksort is stable.
- **C.** A naive recursive in-place quicksort always uses $O(\log n)$ call-stack space.
- **D.** Its worst-case time can be $\Theta(n^2)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, D**

- **A:** Choosing a pivot uniformly at random at each step gives expected runtime $O(n \log n)$ on distinct keys (in fact $\approx 1.39\,n \log_2 n$ comparisons). ✅
- **B:** Standard in-place partitioning performs long-range swaps across the array, which can reorder equal keys. Hence it is **not** stable. ❌
- **C:** A naive recursive quicksort can produce lopsided splits of size $n - 1$ and $0$, creating a call-stack depth of $\Theta(n)$—not $O(\log n)$. (You only guarantee $O(\log n)$ stack depth by recursing on the smaller side first and using tail-recursion elimination on the larger side.) ❌
- **D:** With consistently extreme pivots (e.g., already-sorted input with last-element pivot), runtime degrades to $\Theta(n^2)$. ✅

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Standard in-place Quicksort is **unstable**, has $\Theta(n^2)$ worst-case time, and uses $\Theta(n)$ worst-case stack space without smaller-side-first recursion.
- **Concept Card:** [Card 21](../../../Flashcards/python-dsa/card-21/README.md)
- **Navigation:** [← Previous](../q24/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q26/README.md)
