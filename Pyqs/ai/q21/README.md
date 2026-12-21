# Q21: Propositional Logic (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q21` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 11 — Propositional Semantics: Validity, Satisfiability & Entailment](../../../Flashcards/ai/card-11/README.md) |

## Question
When is the material implication $P \to Q$ false?

- **A.** $P = \text{false}, Q = \text{false}$
- **B.** $P = \text{true}, Q = \text{false}$
- **C.** $P = \text{false}, Q = \text{true}$
- **D.** $P = \text{true}, Q = \text{true}$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** — $P = \text{true}, Q = \text{false}$

Material implication is logically equivalent to $\neg P \lor Q$:

| $P$ | $Q$ | $\neg P$ | $P \to Q \equiv \neg P \lor Q$ |
| :---: | :---: | :---: | :---: |
| F | F | T | **T** (vacuously true) |
| F | T | T | **T** (vacuously true) |
| T | F | F | **F** |
| T | T | F | **T** |

$P \to Q$ is false **solely** when the antecedent $P$ is true and the consequent $Q$ is false. Options **A**, **C**, and **D** all evaluate to true.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A false antecedent makes $P \to Q$ vacuously true; only $T \to F$ yields $F$.
- **Concept Card:** [Card 11 — Propositional Semantics: Validity, Satisfiability & Entailment](../../../Flashcards/ai/card-11/README.md)
- **Navigation:** [← Previous](../q20/README.md) • [All AI PYQs](../README.md) • [Next →](../q22/README.md)
