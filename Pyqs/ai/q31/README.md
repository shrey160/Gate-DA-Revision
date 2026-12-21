# Q31: Predicate Logic (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q31` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../../Flashcards/ai/card-14/README.md) |

## Question
Under ordinary first-order semantics with a nonempty domain, which statements are correct?

- **A.** $\forall x \, \forall y \, R(x, y)$ is equivalent to $\forall y \, \forall x \, R(x, y)$.
- **B.** $\forall x \, \exists y \, R(x, y)$ always entails $\exists y \, \forall x \, R(x, y)$.
- **C.** Different constant names need not denote different objects.
- **D.** $\forall x \, (\text{Student}(x) \to P(x))$ can hold with no students.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluate each statement:
- **A (Correct):** Same-type adjacent quantifiers ($\forall \forall$ or $\exists \exists$) always commute.
- **B (Incorrect):** Mixed quantifiers do **not** commute in that direction. See [Q29](../q29/README.md): on domain $\{a, b\}$ with $R = \{(a,a), (b,b)\}$, $\forall x \, \exists y \, R(x, y)$ is true while $\exists y \, \forall x \, R(x, y)$ is false.
- **C (Correct):** Standard FOL does **not** include the Unique-Name Assumption (UNA) by default—two constants $c_1$ and $c_2$ may refer to the same domain element unless explicitly stated $c_1 \neq c_2$.
- **D (Correct):** If no domain object satisfies $\text{Student}(x)$, the antecedent is false for every $x$, so $\text{Student}(x) \to P(x)$ holds **vacuously** for every $x$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Same-type quantifiers commute; mixed quantifiers ($\forall x \, \exists y$ vs. $\exists y \, \forall x$) do not—and FOL lacks a unique-name assumption unless stated.
- **Concept Card:** [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../../Flashcards/ai/card-14/README.md)
- **Navigation:** [← Previous](../q30/README.md) • [All AI PYQs](../README.md) • [Next →](../q32/README.md)
