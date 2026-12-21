# Q10: Heuristics & A\* (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q10` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 05 — Admissibility vs Consistency (Monotonicity)](../../../Flashcards/ai/card-05/README.md) |

## Question
A grid now permits a diagonal move of cost `1`. Is Manhattan distance to a diagonal neighbour always admissible?

- **A.** Yes, regardless of move set
- **B.** No; it estimates `2` when a one-step diagonal costs `1`
- **C.** Yes, because all distances are nonnegative
- **D.** Only if all diagonal edges are removed after search starts

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** — No; it estimates `2` when a one-step diagonal costs `1`

A heuristic $h$ is **admissible** iff $0 \le h(n) \le h^*(n)$ for every state $n$, where $h^*(n)$ is the true optimal cost to the goal.

Consider moving from $(0, 0)$ to diagonal neighbour $(1, 1)$:
- True optimal cost: $h^*(0,0) = 1$ (one diagonal move).
- Manhattan distance: $h(0,0) = |1 - 0| + |1 - 0| = 2$.

Since $h(n) = 2 > h^*(n) = 1$, Manhattan distance **overestimates** and is therefore **not admissible**. (For an 8-neighbour grid with unit diagonal cost, Chebyshev distance $\max(|\Delta x|, |\Delta y|)$ is admissible instead.)

Why the other options are incorrect:
- **A:** Admissibility depends directly on the allowed actions and their costs.
- **C:** Nonnegativity alone does not prevent overestimation.
- **D:** Removing diagonal edges changes the problem itself; for the stated grid, Manhattan is inadmissible.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Allowing unit-cost diagonal moves breaks Manhattan admissibility immediately—even a single overestimate makes $h$ inadmissible.
- **Concept Card:** [Card 05 — Admissibility vs Consistency (Monotonicity)](../../../Flashcards/ai/card-05/README.md)
- **Navigation:** [← Previous](../q09/README.md) • [All AI PYQs](../README.md) • [Next →](../q11/README.md)
