# Q33: Predicate Logic (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q33` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 15 — Unification, Most General Unifier (MGU) & Occurs Check](../../../Flashcards/ai/card-15/README.md) |

## Question
Why does unifying $x$ with $f(x)$ fail under standard finite-term first-order unification?

- **A.** Variables can never unify with compound terms
- **B.** Function symbols cannot appear in predicates
- **C.** The occurs check rejects a variable inside its own replacement term
- **D.** All unification requires numeric constants

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** — The occurs check rejects a variable inside its own replacement term

Substituting $x / f(x)$ recursively creates an infinite cyclic term:

$$x = f(x) = f(f(x)) = f(f(f(\dots)))$$

Standard first-order logic allows only **finite** Herbrand terms. Therefore, the **occurs check** verifies whether $x \in \text{vars}(t)$ before binding $\{x / t\}$; since $x \in \text{vars}(f(x))$, unification fails.

Why the other options are incorrect:
- **A:** Variables regularly unify with compound terms (e.g., $x$ with $g(a)$ in [Q32](../q32/README.md)).
- **B:** Function symbols are explicitly allowed inside predicates in FOL.
- **D:** Unification works over arbitrary symbols, variables, and terms—not just numeric constants.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always run the **occurs check**: binding a variable $x$ to a term containing $x$ (like $f(x)$) fails in standard finite-term FOL unification.
- **Concept Card:** [Card 15 — Unification, Most General Unifier (MGU) & Occurs Check](../../../Flashcards/ai/card-15/README.md)
- **Navigation:** [← Previous](../q32/README.md) • [All AI PYQs](../README.md) • [Next →](../q34/README.md)
