# P30: t vs Chi-Square Distributions (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P30` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
Which statements are true about standard Student $t$ and chi-square distributions?

- **A.** A $t$ distribution is symmetric about zero.
- **B.** A chi-square variable is nonnegative.
- **C.** As $\text{df} \to \infty$, $t$ converges in distribution to $\mathcal{N}(0, 1)$.
- **D.** A chi-square distribution is symmetric about its mean for every $\text{df}$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C**

- **A (True):** The Student $t_\nu$ PDF is proportional to $(1 + t^2/\nu)^{-(\nu+1)/2}$, which is an even function of $t$, hence symmetric about $0$.
- **B (True):** $\chi^2_k = \sum_{i=1}^k Z_i^2$ is a sum of squares of standard normals, so $\chi^2_k \ge 0$ always.
- **C (True):** As $\nu \to \infty$, $t_\nu \xrightarrow{d} \mathcal{N}(0, 1)$ (its heavier tails tighten toward the normal).
- **D (False):** $\chi^2_k$ is **right-skewed** with skewness $\sqrt{8/k} > 0$ for every finite $k$ (it only approaches symmetry as $k \to \infty$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $t_\nu$ is symmetric with heavier tails than $\mathcal{N}(0,1)$; $\chi^2_k$ is nonnegative and always right-skewed for finite $k$.
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p29/README.md) • [All Maths PYQs](../README.md) • [Next →](../p31/README.md)
