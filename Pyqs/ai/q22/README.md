# Q22: Propositional Logic (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q22` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 11 — Propositional Semantics: Validity, Satisfiability & Entailment](../../../Flashcards/ai/card-11/README.md) |

## Question
Over the two propositional atoms $P$ and $Q$, how many truth assignments satisfy $P \land (P \to Q)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1`

Check all $2^2 = 4$ truth assignments:

| $P$ | $Q$ | $P \to Q$ | $P \land (P \to Q)$ |
| :---: | :---: | :---: | :---: |
| F | F | T | F |
| F | T | T | F |
| T | F | F | F |
| T | T | T | **T** |

$P$ must be true, which forces $Q$ to be true via $P \to Q$ (Modus Ponens). Only **`(T, T)`** satisfies the formula → **`1`** satisfying assignment.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $P \land (P \to Q)$ simplifies logically to $P \land Q$, which has a unique model `(T, T)`.
- **Concept Card:** [Card 11 — Propositional Semantics: Validity, Satisfiability & Entailment](../../../Flashcards/ai/card-11/README.md)
- **Navigation:** [← Previous](../q21/README.md) • [All AI PYQs](../README.md) • [Next →](../q23/README.md)
