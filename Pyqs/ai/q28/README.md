# Q28: Predicate Logic (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q28` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../../Flashcards/ai/card-14/README.md) |

## Question
Which correctly states: *"every student reads at least one book"* (possibly different books for different students)?

- **A.** $\exists y \, (\text{Book}(y) \land \forall x \, (\text{Student}(x) \to \text{Reads}(x, y)))$
- **B.** $\forall x \, (\text{Student}(x) \to \exists y \, (\text{Book}(y) \land \text{Reads}(x, y)))$
- **C.** $\forall x \, (\text{Student}(x) \land \exists y \, \text{Reads}(x, y))$
- **D.** $\exists x \, \forall y \, (\text{Student}(x) \to \text{Reads}(x, y))$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** — $\forall x \, (\text{Student}(x) \to \exists y \, (\text{Book}(y) \land \text{Reads}(x, y)))$

Standard FOL translation rules:
- **Universal ($\forall$)** pairs with **implication ($\to$)**.
- **Existential ($\exists$)** pairs with **conjunction ($\land$)**.
- Placing $\exists y$ *inside* the scope of $\forall x$ allows each student $x$ to choose their **own** book $y$.

Why the other options are incorrect:
- **A:** Putting $\exists y$ *outside* $\forall x$ means *"there is one single book that every student reads"*—much stronger than intended.
- **C:** Using $\land$ with $\forall x$ claims that *every object in the entire domain is a student*, and also omits $\text{Book}(y)$.
- **D:** Wrong quantifier order and omits $\text{Book}(y)$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Pair $\forall$ with $\to$ and $\exists$ with $\land$; $\forall x \, \exists y$ lets the witness $y$ depend on $x$, whereas $\exists y \, \forall x$ demands one universal witness $y$.
- **Concept Card:** [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../../Flashcards/ai/card-14/README.md)
- **Navigation:** [← Previous](../q27/README.md) • [All AI PYQs](../README.md) • [Next →](../q29/README.md)
