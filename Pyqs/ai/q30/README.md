# Q30: Predicate Logic (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q30` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../../Flashcards/ai/card-14/README.md) |

## Question
What is equivalent to $\neg(\forall x \, \exists y \, R(x, y))$?

- **A.** $\forall x \, \forall y \, \neg R(x, y)$
- **B.** $\exists x \, \exists y \, \neg R(x, y)$
- **C.** $\forall x \, \exists y \, \neg R(x, y)$
- **D.** $\exists x \, \forall y \, \neg R(x, y)$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **D** — $\exists x \, \forall y \, \neg R(x, y)$

Push negation inward step by step using quantifier De Morgan's laws ($\neg \forall \equiv \exists \neg$ and $\neg \exists \equiv \forall \neg$):

$$\neg(\forall x \, \exists y \, R(x, y)) \;\equiv\; \exists x \, \neg(\exists y \, R(x, y)) \;\equiv\; \exists x \, \forall y \, \neg R(x, y)$$

Every quantifier flips and the innermost predicate is negated. Options **A**, **B**, and **C** each fail to flip one or both quantifiers correctly.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Pushing $\neg$ past quantifiers flips **every** quantifier ($\forall \leftrightarrow \exists$) and negates the predicate—never leave a quantifier unchanged.
- **Concept Card:** [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../../Flashcards/ai/card-14/README.md)
- **Navigation:** [← Previous](../q29/README.md) • [All AI PYQs](../README.md) • [Next →](../q31/README.md)
