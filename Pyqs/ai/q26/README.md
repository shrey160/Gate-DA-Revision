# Q26: Propositional Logic (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q26` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 13 — Propositional Inference Rules & Resolution Refutation](../../../Flashcards/ai/card-13/README.md) |

## Question
Resolving $(P \lor Q)$ with $(\neg P \lor R)$ on $P$ gives which clause?

- **A.** $Q \lor R$
- **B.** $Q \land R$
- **C.** $P \lor R$
- **D.** The empty clause in every case

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** — $Q \lor R$

By the propositional resolution rule:

$$\frac{P \lor Q, \quad \neg P \lor R}{Q \lor R}$$

The complementary literals $P$ and $\neg P$ cancel out, leaving the **disjunction** of all remaining literals from both clauses: $Q \lor R$.

Why the other options are incorrect:
- **B:** Resolvent clauses are always disjunctions ($\lor$), never conjunctions ($\land$).
- **C:** $P$ was resolved away and cannot remain unless it appeared twice in the same clause.
- **D:** The empty clause ($\square$) is derived only when resolving two *unit* complementary clauses ($P$ and $\neg P$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Resolution cancels **one** complementary pair of literals at a time and takes the disjunction ($\lor$) of all remaining literals.
- **Concept Card:** [Card 13 — Propositional Inference Rules & Resolution Refutation](../../../Flashcards/ai/card-13/README.md)
- **Navigation:** [← Previous](../q25/README.md) • [All AI PYQs](../README.md) • [Next →](../q27/README.md)
