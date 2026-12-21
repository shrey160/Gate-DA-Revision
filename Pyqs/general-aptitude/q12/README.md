# Q12: Infinite Series (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part II — Quantitative Aptitude: Number Theory, Algebra, Probability & DI |
| **Question ID** | `Q12` • GATE DA 2024 PYQ |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 07 — Series (AP / GP), Speed–Distance & Time–Work](../../../Flashcards/general-aptitude/card-07/README.md) |

## Question

What is the sum of the infinite series:

$$2 + \frac{1}{2} + \frac{1}{3} + \frac{1}{4} + \frac{1}{8} + \frac{1}{9} + \frac{1}{16} + \frac{1}{27} + \cdots$$

- **A.** $3$
- **B.** $7/2$
- **C.** $4$
- **D.** $9/2$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B. $7/2$** ($3.5$)

1. Separate the constant term $2$ and split the remaining terms into **two interleaved infinite geometric series** (both with $|r| < 1$, so we can use $S_\infty = \frac{a}{1 - r}$):
   $$S = 2 + \left(\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \frac{1}{16} + \cdots\right) + \left(\frac{1}{3} + \frac{1}{9} + \frac{1}{27} + \cdots\right)$$
2. Sum each geometric progression:
   - First GP ($a = \frac{1}{2}$, $r = \frac{1}{2}$): $\dfrac{1/2}{1 - 1/2} = \dfrac{1/2}{1/2} = 1$
   - Second GP ($a = \frac{1}{3}$, $r = \frac{1}{3}$): $\dfrac{1/3}{1 - 1/3} = \dfrac{1/3}{2/3} = \dfrac{1}{2}$
3. Add all parts together:
   $$S = 2 + 1 + \frac{1}{2} = \mathbf{\frac{7}{2}}$$

Option check:
- **A. $3$** — Incorrect (omits the $\frac{1}{2}$ from the powers-of-$3$ GP).
- **B. $7/2$** — Correct.
- **C. $4$** — Incorrect (mistakes $\sum 3^{-k}$ for $1$ instead of $\frac{1}{2}$).
- **D. $9/2$** — Incorrect (overcounts both subseries).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Spot interleaved geometric series immediately; remember that starting at $r^1$ gives $\frac{r}{1-r}$ (so $\sum_{k\ge 1} \frac{1}{3^k} = \frac{1}{2}$, not $1$).
- **Concept Card:** [Card 07](../../../Flashcards/general-aptitude/card-07/README.md)
- **Navigation:** [← Previous](../q11/README.md) • [All GA PYQs](../README.md) • [Next →](../q13/README.md)
