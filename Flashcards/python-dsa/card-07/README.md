# Card 07: Master Theorem & Standard Recurrences

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M2 — Algorithm Analysis, Sums, Loop Patterns & Recurrences |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | [Checkpoint Q4](../checkpoints/README.md#checkpoint-q4) |
| **Cross-Subject Bridges** | Connects to [Card 19](../card-19/README.md) (Binary search recurrence) & [Card 21](../card-21/README.md) (Merge Sort / Quicksort recurrences) |

## Front Prompt
State the Extended Master Theorem for $T(n) = aT(n/b) + \Theta(n^k \log^p n)$ and key recurrences.

## Core Card Content
- **Extended Master Theorem ($a \ge 1, b > 1$):** Compare $a$ vs $b^k$ (i.e., $n^{\log_b a}$ vs $f(n)$):
  - **$a > b^k$ (Leaf-heavy):** $\Theta(n^{\log_b a})$
  - **$a = b^k$ (Balanced):**
    - $p > -1 \implies \Theta(n^k \log^{p+1} n)$
    - $p = -1 \implies \Theta(n^k \log \log n)$
    - $p < -1 \implies \Theta(n^k)$
  - **$a < b^k$ (Root-heavy):**
    - $p \ge 0 \implies \Theta(n^k \log^p n)$
    - $p < 0 \implies \Theta(n^k)$
- **Standard Recurrences:**
  - $T(n/2) + 1 \to \Theta(\log n)$
  - $2T(n/2) + n \to \Theta(n \log n)$
  - $T(n-1) + n \to \Theta(n^2)$
  - $2T(n-1) + 1 \to \Theta(2^n)$
  - $T(\sqrt{n}) + 1 \to \Theta(\log \log n)$ (substitute $n = 2^m$)
  - $T(n/3) + T(2n/3) + n \to \Theta(n \log n)$ (recursion tree)

> **Exam Trap:** Master Theorem requires a **polynomial gap** in Case 1/3; for $T(n) = 2T(n/2) + n/\log n$, use the $p = -1$ extended rule $\to \Theta(n \log \log n)$.

## Deeper Explanation
- **Intuition behind the 3 cases:**
  - Total work at depth $j$ is $a^j \cdot f(n/b^j) \approx n^k (a/b^k)^j \log^p(n/b^j)$.
  - If $a/b^k > 1$, the geometric series is dominated by its **last term** (the $n^{\log_b a}$ leaves).
  - If $a/b^k = 1$, every level does roughly the same work $n^k$, so multiplying across $\log_b n$ levels yields $\sum_{j=1}^{\log n} (\log n)^p$ — giving $\log^{p+1} n$ for $p > -1$, harmonic $\log \log n$ for $p = -1$, and converging to $O(1)$ for $p < -1$.
  - If $a/b^k < 1$, the geometric series is dominated by its **first term** (the root $f(n)$).
- **When standard Master Theorem doesn't apply:** Non-constant $a$ (e.g., $2^n T(n/2)$), $a < 1$, subtractive subproblems ($T(n-1)$), unequal splits ($T(n/3) + T(2n/3)$), or non-polynomial gaps ($2T(n/2) + n \log n$ — solved via the **Extended** Master rule above!).
- **Change of variable for $T(\sqrt{n}) + 1$:** Let $n = 2^m$ and $S(m) = T(2^m)$. Then $S(m) = S(m/2) + 1 = \Theta(\log m) = \Theta(\log \log n)$.

## Simple Worked Example
Solve $T(n) = 2T(n/2) + n/\log n$ using the recursion tree:
1. $a = 2, b = 2, k = 1, p = -1$. Notice $a = b^k = 2$.
2. Directly from the Extended Master rule ($p = -1$): $T(n) = \Theta(n \log \log n)$.
3. Sanity check by tree levels: at depth $j$ there are $2^j$ nodes each doing $\frac{n/2^j}{\log(n/2^j)} = \frac{n/2^j}{\log n - j}$ work, so level cost is $\frac{n}{\log n - j}$.
4. Summing from $j = 0$ to $\log n - 1$ gives $n \sum_{t=1}^{\log n} \frac{1}{t} = n \cdot H_{\log n} = \Theta(n \log \log n)$.

## Practice & Cross-Links
- **Checkpoints:** [Q4](../checkpoints/README.md#checkpoint-q4)
- **Related PYQs:** [Q12](../../../Pyqs/python-dsa/q12/README.md), [Q14](../../../Pyqs/python-dsa/q14/README.md), [Q23](../../../Pyqs/python-dsa/q23/README.md), [Q25](../../../Pyqs/python-dsa/q25/README.md)
- **Navigation:** [← Previous](../card-06/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-08/README.md)
