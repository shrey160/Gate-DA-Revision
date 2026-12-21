# P08: Conditional Probability (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P08` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 02 — Probability Axioms, Independence vs Mutual Exclusivity](../../../Flashcards/maths/card-02/README.md), [Card 03 — Law of Total Probability & Bayes' Theorem](../../../Flashcards/maths/card-03/README.md) |

## Question
For events $A$ and $B$ with $P(B) > 0$, which expression equals $P(A \mid B)$?

- **A.** $P(A \cap B) / P(B)$
- **B.** $P(A \cup B) / P(B)$
- **C.** $P(B) / P(A)$
- **D.** $P(A)P(B)$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A ($P(A \cap B) / P(B)$)**

By definition of conditional probability, for $P(B) > 0$:
$$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$

- **Why B is false:** $P(A \cup B) / P(B) \ge 1$ whenever $A \not\subseteq B$, so it is not even a valid probability.
- **Why C is false:** $P(B)/P(A)$ is neither bounded by $1$ nor dependent on how $A$ and $B$ overlap.
- **Why D is false:** $P(A)P(B)$ equals $P(A \cap B)$ when $A$ and $B$ are independent, not $P(A \mid B)$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Conditioning restricts the sample space to $B$, so divide the *intersection* probability $P(A \cap B)$ by $P(B)$.
- **Concept Card:** [Card 02](../../../Flashcards/maths/card-02/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p07/README.md) • [All Maths PYQs](../README.md) • [Next →](../p09/README.md)
