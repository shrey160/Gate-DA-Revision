# Q14: Complexity and Invariants (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M2 — Functions, Loops, Recursion & Asymptotic Complexity |
| **Question ID** | `Q14` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 05 — Asymptotic Notation & Growth Hierarchy](../../../Flashcards/python-dsa/card-05/README.md) |

## Question

Let $T(n) = n \cdot \log_2(n)$ for integers $n \ge 2$. Which asymptotic statements hold?

- **A.** $T(n)$ is $O(n^2)$.
- **B.** $T(n)$ is $\Theta(n^2)$.
- **C.** $T(n)$ is $\Omega(n)$.
- **D.** $T(n)$ is $O(\log n)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

For all integers $n \ge 2$, we have $1 \le \log_2(n) \le n$. Multiplying through by $n$ gives:
$$n \le n \log_2(n) \le n^2$$

Evaluating each option:
- **A ($O(n^2)$):** True because $T(n) \le 1 \cdot n^2$ for all $n \ge 2$. (Big-O is an *upper* bound, not necessarily tight.) ✅
- **B ($\Theta(n^2)$):** False because $\lim_{n \to \infty} \frac{n \log_2 n}{n^2} = \lim_{n \to \infty} \frac{\log_2 n}{n} = 0$, so $T(n)$ is strictly smaller ($o(n^2)$). ❌
- **C ($\Omega(n)$):** True because $T(n) \ge 1 \cdot n$ for all $n \ge 2$. ✅
- **D ($O(\log n)$):** False because $\lim_{n \to \infty} \frac{n \log_2 n}{\log_2 n} = \lim_{n \to \infty} n = \infty$. ❌

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Big-$O$ is a loose upper bound and $\Omega$ is a loose lower bound—only $\Theta$ requires a tight match from both sides.
- **Concept Card:** [Card 05](../../../Flashcards/python-dsa/card-05/README.md)
- **Navigation:** [← Previous](../q13/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q15/README.md)
