# Card 19: Linear & Binary Search

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M7 — Searching, Quadratic & D&C Sorting, Lower Bounds |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 11 |
| **Related Checkpoint(s)** | [Checkpoint Q13](../checkpoints/README.md#checkpoint-q13) |
| **Cross-Subject Bridges** | Connects to [Card 07](../card-07/README.md) ($T(n/2)+1$) & [Card 10](../card-10/README.md) (Linked list $\Theta(n)$ lookup) |

## Front Prompt
State the exact comparison counts, recurrence, and prerequisites for Linear and Binary Search.

## Core Card Content
- **Binary Search Recurrence:** $T(n) = T(\lfloor n/2 \rfloor) + 1$ $|$ **Worst 3-way comparisons:** $\lfloor \log_2 n \rfloor + 1$.
- **Linear Search:** Any order, any structure. Best $= 1$, Worst $= n$, Avg successful $= \frac{n + 1}{2}$, Unsuccessful $= n$.
- **Binary Search:** Requires a **sorted array** (random access). Key values:
  - $n = 100 \implies \lfloor \log_2 100 \rfloor + 1 = 7$
  - $n = 1000 \implies \lfloor \log_2 1000 \rfloor + 1 = 10$
  - $n = 1024 \implies \lfloor \log_2 1024 \rfloor + 1 = 11$
- **Comparison tree:** Balanced BST with $n$ internal nodes (successful) and $n + 1$ external leaves (unsuccessful).

> **Exam Trap:** Binary search is **NOT** $O(\log n)$ on a linked list or unsorted array.

## Deeper Explanation
- **Exact worst-case count $\lfloor \log_2 n \rfloor + 1$:** Each 3-way probe (`<`, `=`, `>`) inspects `mid` and shrinks the remaining subarray of size $n$ to at most $\lfloor n/2 \rfloor$. Starting from $n = 1$, $1$ probe is needed ($\lfloor \log_2 1 \rfloor + 1 = 1$). Notice the jump at powers of two: $n = 1023$ needs at most $10$ probes, while $n = 1024$ needs up to $11$.
- **Duplicate keys caveat:** Standard binary search returns *immediately* on `A[mid] == key`, so on `[2, 2, 2]` it returns index `1` (neither first nor last). Finding the leftmost or rightmost occurrence requires continuing to narrow `hi = mid - 1` or `lo = mid + 1` even after seeing a match.
- **2-way vs 3-way comparison distinction:** Some implementations perform only `A[mid] < key` inside the loop (1 comparison per step) and test equality once at the end; standard GATE questions count 1 **midpoint examination** (3-way comparison) per iteration.

## Simple Worked Example
Trace binary search for target `15` in `[1, 2, ..., 15]` (indices `0..14`, `mid = (lo + hi) // 2`):
1. `lo = 0, hi = 14 → mid = 7` (`A[7] = 8 < 15`) $\implies$ `lo = 8`.
2. `lo = 8, hi = 14 → mid = 11` (`A[11] = 12 < 15`) $\implies$ `lo = 12`.
3. `lo = 12, hi = 14 → mid = 13` (`A[13] = 14 < 15`) $\implies$ `lo = 14`.
4. `lo = 14, hi = 14 → mid = 14` (`A[14] = 15 == 15`) $\implies$ **found!**

Total midpoint examinations = **4** ($= \lfloor \log_2 15 \rfloor + 1 = 3 + 1$).

## Practice & Cross-Links
- **Checkpoints:** [Q13](../checkpoints/README.md#checkpoint-q13)
- **Related PYQs:** [Q15](../../../Pyqs/python-dsa/q15/README.md), [Q16](../../../Pyqs/python-dsa/q16/README.md), [Q17](../../../Pyqs/python-dsa/q17/README.md)
- **Navigation:** [← Previous](../card-18/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-20/README.md)
