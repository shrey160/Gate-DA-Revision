# Q25: Propositional Logic (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q25` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 11 — Propositional Semantics: Validity, Satisfiability & Entailment](../../../Flashcards/ai/card-11/README.md) |

## Question
Over exactly three atoms $P, Q, R$, how many models satisfy $(P \lor Q) \land (P \to R) \land (Q \to R)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3`

Notice this is the exact same knowledge base from [Q23](../q23/README.md):
- $P \lor Q$ requires $(P, Q) \in \{(T, F), (F, T), (T, T)\}$ (3 choices; $(F, F)$ is ruled out).
- In every one of those 3 choices, either $P$ is true (so $P \to R$ forces $R = T$) or $Q$ is true (so $Q \to R$ forces $R = T$).

Therefore, $R$ has only **1** valid value (`T`) in all 3 cases. The complete list of valid models $(P, Q, R)$ is:
1. `(T, F, T)`
2. `(F, T, T)`
3. `(T, T, T)`

Total models = **`3`** (out of $2^3 = 8$ possible truth assignments).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** When counting models over $n$ atoms, enumerate the forced variables first—here $P \lor Q$ gives 3 pairs and the two implications lock $R = T$.
- **Concept Card:** [Card 11 — Propositional Semantics: Validity, Satisfiability & Entailment](../../../Flashcards/ai/card-11/README.md)
- **Navigation:** [← Previous](../q24/README.md) • [All AI PYQs](../README.md) • [Next →](../q26/README.md)
