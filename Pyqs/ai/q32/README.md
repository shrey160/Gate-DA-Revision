# Q32: Predicate Logic (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q32` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 15 — Unification, Most General Unifier (MGU) & Occurs Check](../../../Flashcards/ai/card-15/README.md) |

## Question
An MGU (most general unifier) of $\text{Knows}(x, f(y))$ and $\text{Knows}(g(a), f(b))$ is which substitution?

- **A.** $\{x / g(a),\; y / b\}$
- **B.** $\{x / a,\; y / g(b)\}$
- **C.** $\{x / b,\; y / a\}$
- **D.** No unifier exists

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** — $\{x / g(a),\; y / b\}$

Match the two atomic formulas position by position:
1. **Predicate symbol:** $\text{Knows} = \text{Knows}$ (arity 2 matches).
2. **Argument 1:** $x$ vs. $g(a)$ → bind $\{x / g(a)\}$ (occurs check passes: $x \notin \text{vars}(g(a))$).
3. **Argument 2:** $f(y)$ vs. $f(b)$ → outer function $f$ matches; recurse on $y$ vs. $b$ → bind $\{y / b\}$.

Combine substitutions: $\theta = \{x / g(a),\; y / b\}$.

**Verification:** Applying $\theta$ to both expressions yields $\text{Knows}(g(a), f(b))$ identically. Options **B** and **C** fail to make the two formulas equal; **D** is false because a valid finite MGU exists.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unify position by position, recursively matching function symbols and verifying the occurs check at every variable binding.
- **Concept Card:** [Card 15 — Unification, Most General Unifier (MGU) & Occurs Check](../../../Flashcards/ai/card-15/README.md)
- **Navigation:** [← Previous](../q31/README.md) • [All AI PYQs](../README.md) • [Next →](../q33/README.md)
