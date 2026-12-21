# P39: Chi-Square Test of Independence (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P39` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 08 — Hypothesis Testing ($Z$, $t$ & $\chi^2$ Tests)](../../../Flashcards/maths/card-08/README.md) |

## Question
A $2 \times 2$ contingency table has observed counts $\begin{bmatrix} 18 & 12 \\ 22 & 48 \end{bmatrix}$. Test independence at $\alpha = 0.05$ (critical value for $\text{df} = 1$ is $3.841$).

- **A.** Stat $= 0.714$; do not reject.
- **B.** Stat $= 3.841$; reject.
- **C.** Stat $= 7.143$; reject.
- **D.** Stat $= 12.000$; reject.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C (Stat $= 7.143$; reject.)**

1. **Row totals, column totals, and grand total $N$:**
   - Row totals: $R_1 = 18 + 12 = 30$, $\; R_2 = 22 + 48 = 70$
   - Col totals: $C_1 = 18 + 22 = 40$, $\; C_2 = 12 + 48 = 60$
   - Grand total: $N = 100$

2. **Expected counts $E_{ij} = \dfrac{R_i C_j}{N}$:**
   - $E_{11} = \dfrac{30 \times 40}{100} = 12$, $\qquad E_{12} = \dfrac{30 \times 60}{100} = 18$
   - $E_{21} = \dfrac{70 \times 40}{100} = 28$, $\qquad E_{22} = \dfrac{70 \times 60}{100} = 42$

3. **Deviations $O_{ij} - E_{ij}$:**
   Every cell satisfies $|O_{ij} - E_{ij}| = 6$, so $(O_{ij} - E_{ij})^2 = 36$:
   $$\chi^2 = 36\left(\frac{1}{12} + \frac{1}{18} + \frac{1}{28} + \frac{1}{42}\right) = 3 + 2 + 1.2857 + 0.8571 = 7.1429 \approx 7.143$$

4. **Decision:** Since $\text{df} = (r - 1)(c - 1) = (2 - 1)(2 - 1) = 1$ and $7.143 > 3.841$, **reject $H_0$** (independence).

- **Why A is false:** $0.714$ is off by a factor of $10$ (arithmetic error).
- **Why B is false:** $3.841$ is the critical value, not the observed statistic.
- **Why D is false:** $12.000$ is incorrect.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In any $2 \times 2$ table, $|O_{ij} - E_{ij}|$ is identical in all four cells — a great built-in arithmetic check!
- **Concept Card:** [Card 08](../../../Flashcards/maths/card-08/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p38/README.md) • [All Maths PYQs](../README.md) • [Next →](../p40/README.md)
