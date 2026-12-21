# Q13: Probability (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part II — Quantitative Aptitude: Number Theory, Algebra, Probability & DI |
| **Question ID** | `Q13` • GATE DA 2024 PYQ |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 10 — Elementary Statistics, Counting & Probability (GA Level)](../../../Flashcards/general-aptitude/card-10/README.md) |

## Question

The probability of a boy or a girl being born is $1/2$. For a family having exactly three children, what is the probability of having two girls and one boy?

- **A.** $1/8$
- **B.** $3/8$
- **C.** $1/4$
- **D.** $1/2$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B. $3/8$**

1. Each birth is independent with $P(G) = P(B) = \frac{1}{2}$, giving $2^3 = 8$ equally likely ordered outcomes.
2. The favorable outcomes with **two girls and one boy** are:
   $$\{\text{GGB},\ \text{GBG},\ \text{BGG}\}$$
   Count $= \binom{3}{2} = 3$.
3. Probability:
   $$P(\text{2 girls, 1 boy}) = \binom{3}{2} \left(\frac{1}{2}\right)^2 \left(\frac{1}{2}\right)^1 = \frac{3}{8}$$

Option check:
- **A. $1/8$** — Incorrect (forgets the $3$ permutations; gives the probability of one specific order like `GGB`).
- **B. $3/8$** — Correct.
- **C. $1/4$** — Incorrect ($2/8$; undercounts the permutations).
- **D. $1/2$** — Incorrect (confuses with "at least 2 girls", which is $\frac{3 + 1}{8} = \frac{1}{2}$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Because the order of births is not fixed, always multiply $\left(\frac{1}{2}\right)^3$ by $\binom{3}{2} = 3$ arrangements.
- **Concept Card:** [Card 10](../../../Flashcards/general-aptitude/card-10/README.md)
- **Navigation:** [← Previous](../q12/README.md) • [All GA PYQs](../README.md) • [Next →](../q14/README.md)
