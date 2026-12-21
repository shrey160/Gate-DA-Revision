# Q27: Propositional Logic (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q27` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 11 — Propositional Semantics](../../../Flashcards/ai/card-11/README.md), [Card 12 — Logical Equivalences, CNF & Horn Clauses](../../../Flashcards/ai/card-12/README.md), [Card 13 — Resolution Refutation](../../../Flashcards/ai/card-13/README.md) |

## Question
Which statements are correct in classical propositional logic?

- **A.** An inconsistent KB entails every formula.
- **B.** $P \to Q$ and $Q$ always entail $P$.
- **C.** $KB$ entails $q$ iff $KB \land \neg q$ is unsatisfiable.
- **D.** A Horn clause has at most one positive literal.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluate each statement:
- **A (Correct):** *Principle of explosion* (*ex falso quodlibet*). An inconsistent (unsatisfiable) $KB$ has zero models ($\text{Mod}(KB) = \emptyset$). Since $\emptyset \subseteq \text{Mod}(\alpha)$ for every formula $\alpha$, $KB \models \alpha$ holds vacuously for all $\alpha$.
- **B (Incorrect):** This is the fallacy of **affirming the consequent**. Counterexample: $P = F, Q = T$ satisfies both $P \to Q$ and $Q$, while $P$ is false.
- **C (Correct):** Refutation/deduction theorem: $KB \models q \iff (KB \land \neg q)$ is unsatisfiable. This is the exact basis of proof by resolution refutation.
- **D (Correct):** By definition, a **Horn clause** is a disjunction of literals with **at most one positive literal** (a *definite clause* has *exactly* one positive literal).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $KB \models q \iff (KB \land \neg q)$ is unsat; beware the fallacy of affirming the consequent ($P \to Q, Q \not\models P$).
- **Concept Card:** [Card 11 — Propositional Semantics](../../../Flashcards/ai/card-11/README.md)
- **Navigation:** [← Previous](../q26/README.md) • [All AI PYQs](../README.md) • [Next →](../q28/README.md)
