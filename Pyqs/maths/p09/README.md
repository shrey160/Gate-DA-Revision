# P09: Total Probability & Bayes (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P09` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 03 — Law of Total Probability & Bayes' Theorem](../../../Flashcards/maths/card-03/README.md) |

## Question
Factories $F_1$ and $F_2$ produce $60\%$ and $40\%$ of items, with defect rates $1\%$ and $3\%$ respectively. An item is chosen uniformly. Which statements are true?

- **A.** Overall defect probability is $0.018$.
- **B.** Given defective, $P(F_2 \mid D) = 2/3$.
- **C.** Given nondefective, $P(F_1 \mid D^c) = 0.6$.
- **D.** Joint probability $P(F_1 \cap D) = 0.006$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

Given: $P(F_1) = 0.6$, $P(F_2) = 0.4$, $P(D \mid F_1) = 0.01$, $P(D \mid F_2) = 0.03$.

- **D (True):** $P(F_1 \cap D) = P(F_1)P(D \mid F_1) = 0.6 \times 0.01 = 0.006$.
- **A (True):** $P(D) = P(F_1 \cap D) + P(F_2 \cap D) = 0.006 + (0.4)(0.03) = 0.006 + 0.012 = 0.018$.
- **B (True):** $P(F_2 \mid D) = \dfrac{P(F_2 \cap D)}{P(D)} = \dfrac{0.012}{0.018} = \dfrac{2}{3}$.
- **C (False):** $P(D^c) = 1 - 0.018 = 0.982$ and $P(F_1 \cap D^c) = 0.6 \times 0.99 = 0.594$, so:
  $$P(F_1 \mid D^c) = \frac{0.594}{0.982} \approx 0.6049 \neq 0.6$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Because $F_1$ has a lower defect rate than $F_2$, observing a *nondefective* item increases the posterior probability of $F_1$ slightly above its prior $0.6$. *(Note: Source PDF lists $\approx 0.6059$ in the inline note; exact value of $0.594/0.982$ is $0.60488\ldots$ — still $\neq 0.6$.)*
- **Concept Card:** [Card 03](../../../Flashcards/maths/card-03/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p08/README.md) • [All Maths PYQs](../README.md) • [Next →](../p10/README.md)
