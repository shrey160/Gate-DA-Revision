# Q24: Propositional Logic (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q24` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 12 — Logical Equivalences, CNF & Horn Clauses](../../../Flashcards/ai/card-12/README.md) |

## Question
Which is a CNF equivalent of $P \to (Q \land R)$?

- **A.** $P \lor (Q \land R)$
- **B.** $(P \lor Q) \land (P \lor R)$
- **C.** $(\neg P \lor Q) \land (\neg P \lor R)$
- **D.** $\neg P \land Q \land R$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** — $(\neg P \lor Q) \land (\neg P \lor R)$

Convert step by step to Conjunctive Normal Form (a conjunction of disjunctions of literals):
1. **Eliminate implication** ($A \to B \equiv \neg A \lor B$):
   $$\neg P \lor (Q \land R)$$
2. **Distribute $\lor$ over $\land$**:
   $$(\neg P \lor Q) \land (\neg P \lor R)$$

Why the other options are incorrect:
- **A:** Forgot to negate $P$, and is not even in CNF.
- **B:** Forgot to negate $P$ (equivalent to $\neg P \to (Q \land R)$).
- **D:** Wrong connective ($\land$ instead of $\lor$); it forces $P$ to be false and both $Q, R$ to be true.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always eliminate $A \to B$ as $\neg A \lor B$ first, then distribute $\lor$ over $\land$ to obtain CNF clauses.
- **Concept Card:** [Card 12 — Logical Equivalences, CNF & Horn Clauses](../../../Flashcards/ai/card-12/README.md)
- **Navigation:** [← Previous](../q23/README.md) • [All AI PYQs](../README.md) • [Next →](../q25/README.md)
