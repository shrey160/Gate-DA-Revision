# Q11: Heuristics & A\* (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q11` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 05 — Admissibility vs Consistency (Monotonicity)](../../../Flashcards/ai/card-05/README.md), [Card 06 — Heuristic Dominance, Relaxed Problems & Combining Heuristics](../../../Flashcards/ai/card-06/README.md) |

## Question
Let $h_1$ and $h_2$ be nonnegative admissible heuristics with zero values at goals. Which statements are guaranteed?

- **A.** $\max(h_1, h_2)$ is admissible.
- **B.** $h_1 + h_2$ is always admissible.
- **C.** If both are consistent, $\max(h_1, h_2)$ is consistent.
- **D.** Every admissible heuristic is consistent.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

Evaluate each statement:
- **A (Correct):** Since $h_1(n) \le h^*(n)$ and $h_2(n) \le h^*(n)$ for every state $n$, taking the pointwise maximum gives $\max(h_1(n), h_2(n)) \le h^*(n)$. It is admissible and dominates both $h_1$ and $h_2$.
- **B (Incorrect):** Summing can double-count shared work. For example, if $h_1 = h_2 = h^* > 0$, then $h_1 + h_2 = 2h^* > h^*$, which overestimates.
- **C (Correct):** Suppose both are consistent, so for any edge $(u, v)$ with cost $c(u, v)$:
  $$h_1(u) \le c(u, v) + h_1(v) \le c(u, v) + \max(h_1(v), h_2(v))$$
  $$h_2(u) \le c(u, v) + h_2(v) \le c(u, v) + \max(h_1(v), h_2(v))$$
  Therefore, $\max(h_1(u), h_2(u)) \le c(u, v) + \max(h_1(v), h_2(v))$, preserving consistency.
- **D (Incorrect):** Consistency implies admissibility (assuming $h(\text{goal}) = 0$), **not** the converse. See [Q13](../q13/README.md) for a concrete admissible-but-inconsistent counterexample.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $\max(h_1, h_2)$ preserves both admissibility and consistency; $h_1 + h_2$ can overestimate; consistency $\implies$ admissibility, but **not** vice versa.
- **Concept Card:** [Card 06 — Heuristic Dominance, Relaxed Problems & Combining Heuristics](../../../Flashcards/ai/card-06/README.md)
- **Navigation:** [← Previous](../q10/README.md) • [All AI PYQs](../README.md) • [Next →](../q12/README.md)
