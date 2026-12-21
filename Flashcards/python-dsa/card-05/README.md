# Card 05: Asymptotic Notation & Growth Hierarchy

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M2 — Algorithm Analysis, Sums, Loop Patterns & Recurrences |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q5](../checkpoints/README.md#checkpoint-q5) |
| **Cross-Subject Bridges** | Connects to [Card 06](../card-06/README.md) (Loop bounds), [Card 07](../card-07/README.md) (Recurrences) & [Card 22](../card-22/README.md) (Sorting lower bounds) |

## Front Prompt
Define $O$, $\Omega$, $\Theta$, $o$, $\omega$, state the limit test, and order standard growth functions.

## Core Card Content
- **Bounds (for $n \ge n_0$):**
  - $O$ (upper, $f(n) \le c g(n)$)
  - $\Omega$ (lower, $f(n) \ge c g(n)$)
  - $\Theta$ (tight, both $c_1 g(n) \le f(n) \le c_2 g(n)$)
  - $o$ (strict upper, $\lim_{n\to\infty} f/g = 0$)
  - $\omega$ (strict lower, $\lim_{n\to\infty} f/g = \infty$)
- **Limit test:** $\lim_{n\to\infty} \frac{f(n)}{g(n)} = 0 \implies o(g)$; constant $c \in (0, \infty) \implies \Theta(g)$; $\infty \implies \omega(g)$.
- **Growth Order:**
  $$1 < \log\log n < \log n < (\log n)^k < n^\varepsilon < n < n\log n < n^2 < n^3 < 2^n < 3^n < n! < n^n$$
  (for constants $k \ge 1$ and $0 < \varepsilon < 1$).
- **Key identities:** $\log(n!) = \Theta(n \log n)$; $n^{\log m} = m^{\log n}$; $2^{n+1} = \Theta(2^n)$, but $2^{2n} = 4^n \ne \Theta(2^n)$.

> **Exam Trap:** Best/worst/average case describes the **input**; $O$/$\Omega$/$\Theta$ bounds a **function**. $f = O(g)$ does **not** imply $2^f = O(2^g)$.

## Deeper Explanation
- **Constant factor vs exponent shift:** Adding a constant to the exponent ($2^{n+1} = 2 \cdot 2^n$) only multiplies by a constant, so $2^{n+1} = \Theta(2^n)$. Multiplying the exponent by a constant ($2^{2n} = (2^n)^2$) squares the function, so $2^{2n} = \omega(2^n)$.
- **Logarithm trick for comparing huge functions:** When comparing $f(n)$ and $g(n)$ with towers or factorials, take $\log$ of both sides — *but be careful!* $\log f = \Theta(\log g)$ does **not** imply $f = \Theta(g)$ (e.g., $\log(2^{2n}) = 2n = \Theta(n) = \Theta(\log 2^n)$, yet $2^{2n} \ne \Theta(2^n)$). However, if $\log f - \log g \to \infty$, then $f / g \to \infty$ so $f = \omega(g)$.
- **Strict vs non-strict:** If $f = o(g)$, then $f = O(g)$ automatically; however, $f = O(g)$ does **not** imply $f = o(g)$ (e.g., $n = O(n)$ but $n \ne o(n)$).

## Simple Worked Example
Compare $T(n) = n \log_2 n$ against $n^2$, $n$, and $\log n$ for $n \ge 2$:
1. Since $1 \le \log_2 n \le n$ for $n \ge 2$, multiplying through by $n$ gives $n \le n \log_2 n \le n^2$.
2. Therefore $T(n) = O(n^2)$ and $T(n) = \Omega(n)$.
3. Using the limit test: $\lim_{n\to\infty} \frac{n \log_2 n}{n^2} = \lim_{n\to\infty} \frac{\log_2 n}{n} = 0$, so $T(n) = o(n^2)$ (hence **not** $\Theta(n^2)$).
4. And $\lim_{n\to\infty} \frac{n \log_2 n}{\log_2 n} = n \to \infty$, so $T(n) = \omega(\log n)$ (hence **not** $O(\log n)$).

## Practice & Cross-Links
- **Checkpoints:** [Q5](../checkpoints/README.md#checkpoint-q5)
- **Related PYQs:** [Q14](../../../Pyqs/python-dsa/q14/README.md), [Q23](../../../Pyqs/python-dsa/q23/README.md), [Q25](../../../Pyqs/python-dsa/q25/README.md)
- **Navigation:** [← Previous](../card-04/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-06/README.md)
