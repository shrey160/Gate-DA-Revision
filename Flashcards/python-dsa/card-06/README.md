# Card 06: Essential Sums & Loop Analysis Patterns

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M2 — Algorithm Analysis, Sums, Loop Patterns & Recurrences |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q5](../checkpoints/README.md#checkpoint-q5) |
| **Cross-Subject Bridges** | Connects to [Card 13](../card-13/README.md) (Build-heap $O(n)$ sum $\sum i x^i$) & [Card 20](../card-20/README.md) (Quadratic sort loops) |

## Front Prompt
What sums and loop patterns appear repeatedly in GATE complexity analysis?

## Core Card Content
- **Essential Sums:**
  $$\sum_{i=1}^{n} i = \frac{n(n+1)}{2} \quad \Big| \quad \sum_{i=0}^{k} r^i = \frac{r^{k+1}-1}{r-1} \quad \Big| \quad \sum_{i=1}^{n} \frac{1}{i} = \ln n + O(1) \quad \Big| \quad \sum_{i \ge 0} i x^i = \frac{x}{(1-x)^2}$$
- **Single multiplicative loop:** `i = 1; while i < n: i *= 2` $\to \lceil \log_2 n \rceil$.
- **Repeated square root:** `while i > 1: i = sqrt(i)` $\to \Theta(\log \log n)$.
- **Harmonic nested loop:** `for i in 1..n: for j in 1..n step i` $\to \sum_{i=1}^n n/i = \Theta(n \log n)$ (harmonic!).
- **Halving outer + linear inner:** `for i = n down to 1 (i //= 2): for j in 1..i` $\to n + n/2 + n/4 + \dots = \Theta(n)$ (geometric!).
- **Square-root bound:** `for (i = 1; i*i <= n; i++)` $\to \Theta(\sqrt{n})$.

> **Exam Trap:** Halving outer loop with inner `1..i` is $\Theta(n)$, **NOT** $\Theta(n \log n)$.

## Deeper Explanation
- **Why repeated square root is $\Theta(\log \log n)$:** Starting from $i = n$, after $k$ steps $i = n^{1/2^k}$. Stopping when $n^{1/2^k} \le 2$ means $2^k \ge \log_2 n$, so $k \ge \log_2 \log_2 n$.
- **Why $\sum i x^i = x / (1-x)^2$ matters in DSA:** For $|x| < 1$, differentiating $\sum_{i=0}^\infty x^i = \frac{1}{1-x}$ and multiplying by $x$ yields $\frac{x}{(1-x)^2}$. At $x = 1/2$, $\sum_{h=0}^\infty \frac{h}{2^h} = 2$, which proves bottom-up `Build-Heap` runs in $O(n)$ rather than $O(n \log n)$.
- **Triangular loops (`for j in 0..i`):** Whenever the inner loop runs $1, 2, \dots, n$ times, the exact total is $\frac{n(n+1)}{2} = \Theta(n^2)$ — half a square is still $\Theta(n^2)$.

## Simple Worked Example
Compare the two classic look-alike nested loops for $n = 16$:
- **Loop A (Halving outer, inner `1..i`):**
  `i = 16, 8, 4, 2, 1` $\implies$ iterations $= 16 + 8 + 4 + 2 + 1 = 31 \approx 2n = \Theta(n)$.
- **Loop B (Halving outer, inner `1..n`):**
  `i = 16, 8, 4, 2, 1` $\implies$ inner runs $n$ each time $\implies 5 \cdot 16 = n(\lfloor \log_2 n \rfloor + 1) = \Theta(n \log n)$.
- **Loop C (Linear outer `1..n`, inner steps by `i`):**
  Total iterations $= \sum_{i=1}^{n} \lfloor n/i \rfloor \le n H_n = \Theta(n \log n)$.

## Practice & Cross-Links
- **Checkpoints:** [Q5](../checkpoints/README.md#checkpoint-q5)
- **Related PYQs:** [Q11](../../../Pyqs/python-dsa/q11/README.md), [Q12](../../../Pyqs/python-dsa/q12/README.md), [Q13](../../../Pyqs/python-dsa/q13/README.md), [Q14](../../../Pyqs/python-dsa/q14/README.md), [Q24](../../../Pyqs/python-dsa/q24/README.md)
- **Navigation:** [← Previous](../card-05/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-07/README.md)
