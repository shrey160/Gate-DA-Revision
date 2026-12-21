# Card 22: Lower Bounds, Non-Comparison Sorts & Master Table

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M7 — Searching, Quadratic & D&C Sorting, Lower Bounds |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 12 |
| **Related Checkpoint(s)** | [Checkpoint Q13](../checkpoints/README.md#checkpoint-q13), [Checkpoint Q16](../checkpoints/README.md#checkpoint-q16) |
| **Cross-Subject Bridges** | Connects to [Card 02](../card-02/README.md) (Python's Timsort) & [Card 05](../card-05/README.md) ($\log(n!) = \Theta(n \log n)$) |

## Front Prompt
State the comparison-sort lower bound, selection bounds, and the master sorting complexity table.

## Core Card Content
- **Lower Bounds:**
  - Comparison sort: $\lceil \log_2(n!) \rceil = \Omega(n \log n)$
  - Max (or Min) only: $n - 1$
  - Both Min + Max: $\lceil 3n/2 \rceil - 2$
  - 2nd Max (tournament): $n + \lceil \log_2 n \rceil - 2$

| Algorithm | Best | Average | Worst | Space | Stable / In-Place |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Bubble (flag)** | $n$ | $n^2$ | $n^2$ | $1$ | Yes / Yes |
| **Selection** | $n^2$ | $n^2$ | $n^2$ | $1$ | No / Yes |
| **Insertion** | $n$ | $n^2$ | $n^2$ | $1$ | Yes / Yes |
| **Merge Sort** | $n \log n$ | $n \log n$ | $n \log n$ | $n$ | Yes / No |
| **Quicksort** | $n \log n$ | $n \log n$ | $n^2$ | $\log n$ | No / Yes |
| **Heapsort** | $n \log n$ | $n \log n$ | $n \log n$ | $1$ | No / Yes |
| **Counting** | $n + k$ | $n + k$ | $n + k$ | $n + k$ | Yes / No |
| **Timsort** | $n$ | $n \log n$ | $n \log n$ | $n$ | Yes / No |

> **Note:** In the source PDF, Counting and Timsort share one combined row (`n+k / n`, `n+k / n log n`, `n+k / n log n`, `n+k / n`, `Yes / No`); separated above for clarity. Quicksort space listed is average call-stack depth ($O(n)$ worst case without smaller-first tail recursion).

## Deeper Explanation
- **Decision-tree proof for $\lceil \log_2(n!) \rceil$:** Any comparison sort distinguishes among all $n!$ possible input permutations using binary comparisons (`<` vs `≥`). A binary tree of height $h$ has at most $2^h$ leaves, so $2^h \ge n! \implies h \ge \lceil \log_2(n!) \rceil$. By Stirling's approximation, $\log_2(n!) = n \log_2 n - n \log_2 e + O(\log n) = \Theta(n \log n)$.
- **Why $\lceil 3n/2 \rceil - 2$ beats $2n - 3$ for Min + Max:** Pair elements into $\lfloor n/2 \rfloor$ pairs (`1` comparison per pair to find local winner and local loser). Track the global max among the winners and global min among the losers. For even $n$: $\frac{n}{2} + \left(\frac{n}{2} - 1\right) + \left(\frac{n}{2} - 1\right) = \frac{3n}{2} - 2$.
- **Why 2nd Max needs only $n + \lceil \log_2 n \rceil - 2$:** Run a knockout tournament ($n - 1$ comparisons) to find the overall maximum. The 2nd maximum **must** have lost directly to the overall winner! The winner played at most $\lceil \log_2 n \rceil$ matches, so finding the max among its beaten opponents takes $\lceil \log_2 n \rceil - 1$ more comparisons: $(n - 1) + (\lceil \log_2 n \rceil - 1) = n + \lceil \log_2 n \rceil - 2$.
- **How Counting Sort breaks $\Omega(n \log n)$:** It does **not** compare elements pairwise; instead it indexes directly into a frequency array of size $k$ (assuming integer keys in a small known range of width $k$).

## Simple Worked Example
Compute exact optimal lower-bound values for $n = 5$ and $n = 10$:
1. **Min worst-case comparisons to sort $n = 5$:**
   $5! = 120$. Since $2^6 = 64 < 120 \le 128 = 2^7$, $\lceil \log_2 5! \rceil = \mathbf{7}$ comparisons.
2. **Min + Max for $n = 10$:**
   $\lceil 3(10)/2 \rceil - 2 = 15 - 2 = \mathbf{13}$ comparisons (vs naive $2(10) - 3 = 17$).
3. **2nd Max for $n = 10$:**
   $10 + \lceil \log_2 10 \rceil - 2 = 10 + 4 - 2 = \mathbf{12}$ comparisons.

## Practice & Cross-Links
- **Checkpoints:** [Q13](../checkpoints/README.md#checkpoint-q13), [Q16](../checkpoints/README.md#checkpoint-q16)
- **Related PYQs:** [Q21](../../../Pyqs/python-dsa/q21/README.md), [Q22](../../../Pyqs/python-dsa/q22/README.md), [Q23](../../../Pyqs/python-dsa/q23/README.md), [Q25](../../../Pyqs/python-dsa/q25/README.md)
- **Navigation:** [← Previous](../card-21/README.md) • [All Python & DSA Cards](../README.md)
