# P29: Chi-Square Statistic (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P29` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 08 — Hypothesis Testing ($Z$, $t$ & $\chi^2$ Tests)](../../../Flashcards/maths/card-08/README.md) |

## Question
An i.i.d. sample of size $n = 11$ from a normal population has sample variance $s^2 = 4$ and null variance $\sigma_0^2 = 2$. Find $\dfrac{(n - 1)s^2}{\sigma_0^2}$.

- **A.** $10$
- **B.** $20$
- **C.** $22$
- **D.** $40$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B ($20$)**

Substitute $n = 11$, $s^2 = 4$, and $\sigma_0^2 = 2$:
$$\chi^2 = \frac{(n - 1)s^2}{\sigma_0^2} = \frac{(11 - 1) \times 4}{2} = 10 \times 2 = 20$$

Under $H_0: \sigma^2 = \sigma_0^2$ and normality, this follows $\chi^2_{10}$.

- **Why A is false:** $10$ divides by $\sigma_0^4 = 4$ instead of $\sigma_0^2 = 2$, or uses $s = 2$ instead of $s^2 = 4$.
- **Why C is false:** $22 = 11 \times 4 / 2$ mistakenly uses $n$ instead of $n - 1$.
- **Why D is false:** $40 = (11 - 1) \times 4$ forgets to divide by $\sigma_0^2 = 2$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The variance chi-square statistic uses $(n - 1)$ and the *variances* $s^2, \sigma_0^2$—never $n$ or the SDs.
- **Concept Card:** [Card 08](../../../Flashcards/maths/card-08/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p28/README.md) • [All Maths PYQs](../README.md) • [Next →](../p30/README.md)
