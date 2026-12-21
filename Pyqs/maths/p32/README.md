# P32: Central Limit Theorem (Sum) (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P32` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
Let $X_1, \dots, X_{100}$ be i.i.d. with mean $3$ and variance $4$. Using CLT and $\Phi(1) = 0.8413$, approximate $P\!\left(\sum X_i > 320\right)$.

- **A.** $0.1587$
- **B.** $0.5000$
- **C.** $0.8413$
- **D.** $0.9772$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A ($0.1587$)**

Let $S = \sum_{i=1}^{100} X_i$. By the CLT, $S \approx \mathcal{N}(n\mu, n\sigma^2)$:
- **Mean of sum:** $E[S] = 100 \times 3 = 300$
- **Variance of sum:** $\operatorname{Var}(S) = 100 \times 4 = 400 \implies \text{SD}(S) = \sqrt{400} = 20$
- **Standardize:**
  $$z = \frac{320 - 300}{20} = 1$$

Because the question asks for the **upper tail** ($S > 320$):
$$P(S > 320) \approx 1 - \Phi(1) = 1 - 0.8413 = 0.1587$$

- **Why B is false:** $0.5000$ would be $P(S > 300)$.
- **Why C is false:** $0.8413 = \Phi(1)$ is the lower tail $P(S \le 320)$.
- **Why D is false:** $0.9772 = \Phi(2)$ uses the wrong $z$-score.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For a sum of $n$ i.i.d. variables, $\operatorname{Var}(S) = n\sigma^2$ so $\text{SD}(S) = \sigma\sqrt{n}$—and watch the inequality direction ($>$ means $1 - \Phi(z)$).
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p31/README.md) • [All Maths PYQs](../README.md) • [Next →](../p33/README.md)
