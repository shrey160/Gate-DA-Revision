# Q23: Propositional Logic (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q23` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 11 — Propositional Semantics](../../../Flashcards/ai/card-11/README.md), [Card 13 — Propositional Inference Rules & Resolution Refutation](../../../Flashcards/ai/card-13/README.md) |

## Question
$KB = \{P \lor Q,\; P \to R,\; Q \to R\}$. Which formulas are entailed by $KB$?

- **A.** $R$
- **B.** $P$
- **C.** $Q$
- **D.** $P \lor Q$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, D**

Find all models of $KB$ over $\{P, Q, R\}$:
- $P \lor Q$ rules out $(P, Q) = (F, F)$.
- In the remaining three cases—$(T, F)$, $(F, T)$, $(T, T)$—at least one of $P$ or $Q$ is true, so $P \to R$ and $Q \to R$ force $R = T$.

Thus the exact models of $KB$ are:
$$(T, F, T),\quad (F, T, T),\quad (T, T, T)$$

Check entailment ($KB \models \alpha$ iff $\alpha$ is true in *every* model of $KB$):
- **A ($R$):** True in all 3 models → **Entailed** (also follows by proof by cases / resolution).
- **B ($P$):** False in $(F, T, T)$ → **Not entailed**.
- **C ($Q$):** False in $(T, F, T)$ → **Not entailed**.
- **D ($P \lor Q$):** Directly listed in $KB$, so true in all 3 models → **Entailed**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A formula is entailed iff it holds in *every* model of $KB$; knowing $P \lor Q$ entails $R$ by cases without pinning down whether $P$ or $Q$ individually holds.
- **Concept Card:** [Card 11 — Propositional Semantics](../../../Flashcards/ai/card-11/README.md)
- **Navigation:** [← Previous](../q22/README.md) • [All AI PYQs](../README.md) • [Next →](../q24/README.md)
