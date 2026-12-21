# P04: Probability Axioms (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P04` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Probability Axioms, Independence vs Mutual Exclusivity](../../../Flashcards/maths/card-02/README.md) |

## Question
Events $A$ and $B$ satisfy $P(A) = 0.62$, $P(B) = 0.47$, and $P(A \cap B) = 0.21$. What is $P(A \cup B)$?

- **A.** $0.68$
- **B.** $0.88$
- **C.** $1.09$
- **D.** $0.29$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B ($0.88$)**

By the addition rule (inclusion–exclusion):
$$P(A \cup B) = P(A) + P(B) - P(A \cap B) = 0.62 + 0.47 - 0.21 = 0.88$$

- **Why A is false:** $0.68$ subtracts $2 \times 0.21$ instead of $0.21$ (arithmetic error; equals $P(A \triangle B) + 0.01$—actually $0.62 + 0.47 - 0.41$).
- **Why C is false:** $1.09 = P(A) + P(B)$ forgets to subtract the intersection and even violates the axiom $P(E) \le 1$.
- **Why D is false:** $0.29 = 0.62 \times 0.47 \approx 0.2914$ is the product $P(A)P(B)$, not the union.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Any probability exceeding $1$ (like $1.09$) is immediately impossible—always subtract $P(A \cap B)$.
- **Concept Card:** [Card 02](../../../Flashcards/maths/card-02/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p03/README.md) • [All Maths PYQs](../README.md) • [Next →](../p05/README.md)
