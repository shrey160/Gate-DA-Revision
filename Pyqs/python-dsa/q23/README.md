# Q23: Merge Sort and Quicksort (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M4 — Merge Sort & Quicksort |
| **Question ID** | `Q23` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 07 — Master Theorem & Standard Recurrences](../../../Flashcards/python-dsa/card-07/README.md), [Card 21 — Divide & Conquer Sorts: Merge Sort & Quicksort](../../../Flashcards/python-dsa/card-21/README.md) |

## Question

For powers of two $n$, $T(n) = 2 \cdot T(n/2) + n$ with $T(1) = 1$. What is the tight asymptotic bound?

- **A.** $\Theta(\log n)$
- **B.** $\Theta(n)$
- **C.** $\Theta(n \log n)$
- **D.** $\Theta(n^2)$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** ($\Theta(n \log n)$)

**Method 1 — Master Theorem:**
Here $a = 2$, $b = 2$, and $f(n) = n$.
Compute the watershed function:
$$n^{\log_b a} = n^{\log_2 2} = n^1 = n$$
Since $f(n) = \Theta(n^{\log_b a})$, **Case 2** applies:
$$T(n) = \Theta\left(n^{\log_b a} \log n\right) = \Theta(n \log n)$$

**Method 2 — Recursion Tree:**
- There are $\log_2 n$ internal levels, each doing total merge work $n$.
- The base level has $n$ leaves, each costing $T(1) = 1$.
- Total: $T(n) = n \log_2 n + n = \Theta(n \log n)$.

**Why other options are false:**
- **A & B:** Strictly too small (even the single top-level combine costs $n$, and there are $\log_2 n$ levels).
- **D:** Strictly too large ($n \log_2 n = o(n^2)$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $T(n) = 2T(n/2) + n$ is the canonical Master Theorem Case 2 recurrence (Merge Sort) solving to $\Theta(n \log n)$.
- **Concept Card:** [Card 07](../../../Flashcards/python-dsa/card-07/README.md) • [Card 21](../../../Flashcards/python-dsa/card-21/README.md)
- **Navigation:** [← Previous](../q22/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q24/README.md)
