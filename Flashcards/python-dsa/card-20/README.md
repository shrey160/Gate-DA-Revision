# Card 20: Quadratic Sorts & Inversions

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M7 — Searching, Quadratic & D&C Sorting, Lower Bounds |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 11 |
| **Related Checkpoint(s)** | [Checkpoint Q14](../checkpoints/README.md#checkpoint-q14) |
| **Cross-Subject Bridges** | Connects to [Card 21](../card-21/README.md) (Merge/Quick beats $\Omega(n^2)$ swap limit) & [Card 22](../card-22/README.md) (Master table) |

## Front Prompt
Define inversions and compare Bubble, Selection, and Insertion Sort pass behavior & exact counts.

## Core Card Content
- **Inversion:** Pair $(i, j)$ with $i < j$ and $A[i] > A[j]$.
  - Max $= \frac{n(n - 1)}{2}$ (strictly reversed)
  - Avg $= \frac{n(n - 1)}{4}$ (uniform random permutation)
- **Insertion Sort:** Shifts $=$ inversions $I$; running time $\Theta(n + I)$. Best (sorted): $n - 1$ comps, $0$ shifts. **Stable & online.**
- **Bubble Sort:** Pass $i$ makes $n - i$ comps and places $i$ largest at end; swaps $=$ inversions $I$. With early-stop flag: best $n - 1$ comps.
- **Selection Sort:** Finds min of unsorted suffix and swaps to front. Always $\frac{n(n - 1)}{2}$ comps (input-independent), $\le n - 1$ swaps (**fewest worst-case swaps**), **NOT stable**.

> **Exam Trap:** Changing `a[j] > key` to `>=` in Insertion Sort breaks **stability**.

## Deeper Explanation
- **Why any adjacent-swap sort is $\Omega(n^2)$ average:** Each swap of adjacent elements removes **at most 1 inversion**. Since a random permutation has $\frac{n(n-1)}{4}$ expected inversions, both Bubble Sort and Insertion Sort must perform $\Omega(n^2)$ swaps/shifts on average.
- **Expected inversions proof:** For each of the $\binom{n}{2}$ pairs $(i, j)$ with $i < j$, by symmetry $P(A[i] > A[j]) = 1/2$. By linearity of expectation, $\mathbb{E}[I] = \frac{1}{2}\binom{n}{2} = \frac{n(n-1)}{4}$.
- **Why Selection Sort is unstable:** Consider `[(2, 'a'), (2, 'b'), (1, 'c')]`. Pass 1 finds minimum `(1, 'c')` at index `2` and swaps it with index `0` (`(2, 'a')`), producing `[(1, 'c'), (2, 'b'), (2, 'a')]` — `(2, 'a')` jumped past `(2, 'b')`!
- **Almost-sorted data:** When $I = O(n)$ (e.g., each element is at most $k$ positions from its sorted spot with constant $k$), Insertion Sort runs in $\Theta(n + I) = \Theta(n)$ — faster in practice than Merge Sort or Quicksort!

## Simple Worked Example
Compare 2 passes of each sort on `[4, 3, 2, 1, 5]`:
- **Selection Sort (min to front):**
  - Pass 1: min of `[4, 3, 2, 1, 5]` is `1` (idx 3); swap with idx 0 $\to$ `[1, 3, 2, 4, 5]`.
  - Pass 2: min of `[3, 2, 4, 5]` is `2` (idx 2); swap with idx 1 $\to$ **`[1, 2, 3, 4, 5]` (sorted!)**.
- **Bubble Sort (adjacent swaps, L$\to$R):**
  - Pass 1: `[3, 2, 1, 4, 5]`.
  - Pass 2: `[2, 1, 3, 4, 5]` (not yet sorted).
- **Insertion Sort (insert next key into sorted prefix):**
  - Pass 1 (insert `3`): `[3, 4, 2, 1, 5]`.
  - Pass 2 (insert `2`): `[2, 3, 4, 1, 5]` (not yet sorted).

## Practice & Cross-Links
- **Checkpoints:** [Q14](../checkpoints/README.md#checkpoint-q14)
- **Related PYQs:** [Q18](../../../Pyqs/python-dsa/q18/README.md), [Q19](../../../Pyqs/python-dsa/q19/README.md), [Q20](../../../Pyqs/python-dsa/q20/README.md), [Q21](../../../Pyqs/python-dsa/q21/README.md)
- **Navigation:** [← Previous](../card-19/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-21/README.md)
