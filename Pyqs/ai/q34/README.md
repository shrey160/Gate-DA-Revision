# Q34: Predicate Logic (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q34` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 16 — FOL to CNF Conversion, Skolemization & FOL Resolution](../../../Flashcards/ai/card-16/README.md) |

## Question
Skolemize $\forall x \, \exists y \, R(x, y)$. What witness form preserves satisfiability in the expanded signature?

- **A.** A fresh constant $c$ independent of $x$
- **B.** A fresh function $f(x)$
- **C.** The same free variable $y$ with no quantifier
- **D.** Delete the predicate $R$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** — A fresh function $f(x)$

When eliminating an existential quantifier $\exists y$ during FOL-to-CNF conversion, the Skolem term must depend on **every enclosing universally quantified variable**.

Here, $\exists y$ sits inside the scope of $\forall x$, so the witness $y$ may vary with $x$. Replace $y$ with a fresh Skolem function $f(x)$:

$$\forall x \, \exists y \, R(x, y) \;\xrightarrow{\text{Skolemize}}\; \forall x \, R(x, f(x))$$

This preserves **equisatisfiability** (not logical equivalence) in the expanded signature.

Why the other options are incorrect:
- **A:** Using a fresh constant $c$ produces $\forall x \, R(x, c)$, which is strictly stronger ($\exists y \, \forall x \, R(x, y)$) and can turn a satisfiable formula unsatisfiable!
- **C:** Dropping $\exists y$ and leaving $y$ free implicitly treats $y$ as universally quantified ($\forall x \, \forall y \, R(x, y)$), completely changing the meaning.
- **D:** Deleting $R$ destroys the formula.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use a **Skolem constant** only when $\exists y$ has *no* enclosing $\forall$; if $\exists y$ lies inside $\forall x_1 \dots \forall x_k$, use a fresh **Skolem function** $f(x_1, \dots, x_k)$.
- **Concept Card:** [Card 16 — FOL to CNF Conversion, Skolemization & FOL Resolution](../../../Flashcards/ai/card-16/README.md)
- **Navigation:** [← Previous](../q33/README.md) • [All AI PYQs](../README.md) • [Next →](../q35/README.md)
