# P43: Student t Moments (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P43` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
$T$ has a Student $t$ distribution with $1$ degree of freedom (Cauchy). Which statement is correct?

- **A.** Its mean is $0$ because it is symmetric.
- **B.** Its mean is undefined although symmetric about $0$.
- **C.** Its variance is $1$.
- **D.** It is standard normal.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B (Its mean is undefined although symmetric about $0$.)**

For a Student $t_\nu$ distribution:
- The mean exists (and equals $0$) **only for $\nu > 1$**.
- The variance exists (and equals $\frac{\nu}{\nu - 2}$) **only for $\nu > 2$**.

When $\nu = 1$, the density is the standard Cauchy PDF $f(t) = \dfrac{1}{\pi(1 + t^2)}$. Because $\displaystyle\int_{-\infty}^{\infty} \frac{|t|}{\pi(1 + t^2)}\,dt = \infty$, the expectation $E[T]$ does not exist (is undefined), even though the PDF is symmetric about $0$.

- **Why A is false:** Symmetry only implies $E[T] = 0$ *if* $E[|T|] < \infty$.
- **Why C is false:** Variance does not even exist for $\nu \le 2$ (and for $\nu > 2$, $\operatorname{Var}(T) = \nu/(\nu - 2) > 1$).
- **Why D is false:** $t_\nu$ approaches $\mathcal{N}(0, 1)$ only as $\nu \to \infty$, not at $\nu = 1$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $t_1$ (Cauchy) is the classic counterexample proving symmetry does not guarantee a mean of $0$ ($E[|T|] = \infty$).
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p42/README.md) • [All Maths PYQs](../README.md) • [Next →](../p44/README.md)
