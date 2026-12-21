# P05: Mutual Exclusion vs Independence (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P05` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Probability Axioms, Independence vs Mutual Exclusivity](../../../Flashcards/maths/card-02/README.md) |

## Question
Events $A$ and $B$ have $P(A) = 0.4$ and $P(B) = 0.5$. Which statements are necessarily true if $A$ and $B$ are mutually exclusive?

- **A.** $P(A \cap B) = 0$.
- **B.** $A$ and $B$ are independent.
- **C.** $P(A \cup B) = 0.9$.
- **D.** $P(A^c \cap B) = 0.5$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Since $A$ and $B$ are mutually exclusive (disjoint), $A \cap B = \emptyset$:
- **A (True):** $P(A \cap B) = P(\emptyset) = 0$.
- **B (False):** Independence requires $P(A \cap B) = P(A)P(B) = 0.4 \times 0.5 = 0.2$, which contradicts $P(A \cap B) = 0$.
- **C (True):** $P(A \cup B) = P(A) + P(B) - P(A \cap B) = 0.4 + 0.5 - 0 = 0.9$.
- **D (True):** Because $A$ and $B$ are disjoint, $B \subseteq A^c$, so $A^c \cap B = B$ and $P(A^c \cap B) = P(B) = 0.5$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Two events with positive probabilities can *never* be both mutually exclusive and independent.
- **Concept Card:** [Card 02](../../../Flashcards/maths/card-02/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p04/README.md) • [All Maths PYQs](../README.md) • [Next →](../p06/README.md)
