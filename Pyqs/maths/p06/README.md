# P06: Independence (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P06` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Probability Axioms, Independence vs Mutual Exclusivity](../../../Flashcards/maths/card-02/README.md) |

## Question
$P(A) = 0.3$, $P(B) = 0.6$, and $A$ and $B$ are independent. Find $P(A \cup B)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.72`

Because $A$ and $B$ are independent:
$$P(A \cap B) = P(A)P(B) = 0.3 \times 0.6 = 0.18$$

By the addition rule:
$$P(A \cup B) = P(A) + P(B) - P(A \cap B) = 0.3 + 0.6 - 0.18 = 0.72$$

*(Check via complement: $P(A \cup B) = 1 - P(A^c)P(B^c) = 1 - (0.7)(0.4) = 1 - 0.28 = 0.72$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Do not confuse independent with mutually exclusive—for independent events, $P(A \cap B) = P(A)P(B)$, not $0$.
- **Concept Card:** [Card 02](../../../Flashcards/maths/card-02/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p05/README.md) • [All Maths PYQs](../README.md) • [Next →](../p07/README.md)
