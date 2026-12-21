# P40: Chi-Square Test of Variance (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P40` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 08 — Hypothesis Testing ($Z$, $t$ & $\chi^2$ Tests)](../../../Flashcards/maths/card-08/README.md) |

## Question
Sample $n = 20$ i.i.d. from a normal population has $s^2 = 6$. Testing $H_0: \sigma^2 = 4$, which statements are true?

- **A.** The test statistic is $28.5$.
- **B.** Under $H_0$, it follows $\chi^2_{19}$.
- **C.** Formula is $(n - 1)s^2 / \sigma_0^2$.
- **D.** Remains exact $\chi^2$ without normality.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C**

- **C (True):** The one-sample variance test statistic is $\chi^2 = \dfrac{(n - 1)s^2}{\sigma_0^2}$.
- **A (True):** Substituting $n = 20$, $s^2 = 6$, and $\sigma_0^2 = 4$:
  $$\chi^2 = \frac{(20 - 1) \times 6}{4} = \frac{114}{4} = 28.5$$
- **B (True):** Under normality and $H_0: \sigma^2 = \sigma_0^2$, the statistic follows $\chi^2_{n-1} = \chi^2_{19}$.
- **D (False):** Unlike the large-sample mean test (which CLT saves), the exact $\chi^2$ distribution for variance **critically requires normality** and is very sensitive to heavy tails / skewness.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The chi-square variance test/CI is *not* robust to non-normality — CLT does not make $(n-1)s^2/\sigma_0^2$ follow $\chi^2_{n-1}$.
- **Concept Card:** [Card 08](../../../Flashcards/maths/card-08/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p39/README.md) • [All Maths PYQs](../README.md) • [Next →](../p41/README.md)
