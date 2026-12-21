# Card 21: Divide & Conquer Sorts: Merge Sort & Quicksort

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M7 — Searching, Quadratic & D&C Sorting, Lower Bounds |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 12 |
| **Related Checkpoint(s)** | [Checkpoint Q15](../checkpoints/README.md#checkpoint-q15) |
| **Cross-Subject Bridges** | Connects to [Card 07](../card-07/README.md) (Master Theorem $2T(n/2)+n$) & [Card 22](../card-22/README.md) (Master table) |

## Front Prompt
State the exact recurrences, merge/partition rules, and comparison counts for Merge Sort and Quicksort.

## Core Card Content
- **Merge Sort:** $T(n) = 2T(n/2) + \Theta(n) = \Theta(n \log n)$ in **all** cases. **Stable**, **NOT in-place** ($\Theta(n)$ auxiliary array). Merging sizes $m, n$ takes **$\min(m, n)$** to **$m + n - 1$** comparisons. Total merge operations: $n - 1$.
- **Quicksort:** **In-place**, **NOT stable**. Best/avg $\Theta(n \log n)$; worst $\Theta(n^2)$ when pivot is min/max (e.g., sorted input with end pivot). Any constant-fraction split (e.g., `1 : 9`) is **still $\Theta(n \log n)$**.
- **Randomized Quicksort:**
  $$T(n) = \frac{1}{n} \sum_{k=0}^{n-1} \big[T(k) + T(n - k - 1)\big] + O(n) \longrightarrow \text{expected } \approx 2n \ln n \approx 1.39\, n \log_2 n \text{ comps}$$

> **Exam Trap:** In Merge Sort, use `L[i] <= R[j]` (not `<`) to preserve **stability**. Quicksort recursion stack is $O(\log n)$ avg, $O(n)$ worst.

## Deeper Explanation
- **Best-case vs worst-case merge comparisons:** Merging runs of lengths $m$ and $n$:
  - *Best case:* every element of the shorter run is smaller than the first element of the longer run $\implies \min(m, n)$ comparisons, then copy the rest.
  - *Worst case:* runs interleave until 1 element remains total $\implies m + n - 1$ comparisons (never $m + n$, because the final leftover element needs no comparison).
- **Why a `1 : 9` constant split is still $\Theta(n \log n)$:** Every level of the recursion tree does at most $cn$ work, and the longest root-to-leaf path shrinks by $9/10$ each step, giving depth $\log_{10/9} n = \Theta(\log n)$. Total work $= O(n \log n)$!
- **Lomuto partition on sorted input (last-element pivot):** Every element `A[j]` satisfies `A[j] <= pivot`, so the boundary pointer `i` advances on **every** iteration and `swap(A[i], A[j])` swaps each element with itself (**0 non-self swaps**), while pivot splits are maximally lopsided: `(n-1, 0), (n-2, 0), ..., (1, 0)` giving $\frac{n(n-1)}{2}$ comparisons!
- **Quicksort stack space optimization:** Recursing on the **smaller** partition first (and tail-looping on the larger) guarantees $O(\log n)$ auxiliary call-stack space even when time is $\Theta(n^2)$!

## Simple Worked Example
Trace **both** Checkpoint Q15 scenarios:
1. **Merge Sort on sorted `[0, 1, 2, 3, 4, 5, 6, 7]` ($n = 8$):**
   - Level 1: 4 merges of `(1, 1)` $\to$ each takes $\min(1, 1) = 1$ comp $\implies 4 \times 1 = 4$.
   - Level 2: 2 merges of `(2, 2)` $\to$ each takes $\min(2, 2) = 2$ comps $\implies 2 \times 2 = 4$.
   - Level 3: 1 merge of `(4, 4)` $\to$ takes $\min(4, 4) = 4$ comps $\implies 1 \times 4 = 4$.
   - **Total = $4 + 4 + 4 = 12$ comparisons.**
2. **Lomuto Quicksort on sorted `[60, 70, 80, 90, 100]` ($n = 5$):**
   - Splits of sizes `4, 3, 2, 1` compare `4 + 3 + 2 + 1 = 10` times against the pivot.
   - Because every element $\le$ pivot, every swap is a self-swap $\implies$ **0 non-self swaps**.

## Practice & Cross-Links
- **Checkpoints:** [Q15](../checkpoints/README.md#checkpoint-q15)
- **Related PYQs:** [Q21](../../../Pyqs/python-dsa/q21/README.md), [Q22](../../../Pyqs/python-dsa/q22/README.md), [Q23](../../../Pyqs/python-dsa/q23/README.md), [Q24](../../../Pyqs/python-dsa/q24/README.md), [Q25](../../../Pyqs/python-dsa/q25/README.md)
- **Navigation:** [← Previous](../card-20/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-22/README.md)
