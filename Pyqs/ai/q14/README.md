# Q14: Heuristics & A\* (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q14` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 05 — Admissibility vs Consistency (Monotonicity)](../../../Flashcards/ai/card-05/README.md) |

## Question
In [Q13](../q13/README.md), what change restores an optimal returned cost with the given admissible heuristic?

- **A.** Stop when `G` is first generated
- **B.** Ignore $g$ and prioritize only $h$
- **C.** Reopen an expanded state whenever a strictly better $g$ is found
- **D.** Never compare alternative paths to a state

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** — Reopen an expanded state whenever a strictly better $g$ is found

In [Q13](../q13/README.md), when `B(1, 4)` is expanded, it discovers a strictly cheaper path to `A` with $g(A) = 2 < 3$. If A\* **reopens** closed state `A` and inserts `A(2, 2)` back into the open set:
1. `A(2, 2)` pops before `G(5, 5)`.
2. `A` relaxes `G` to $g = 2 + 2 = 4, f = 4$.
3. `G(4, 4)` pops and returns the true optimal cost **`4`**.

Why the other options are incorrect:
- **A:** Stopping on first generation already returns suboptimal `5` (and is even worse in general graphs like [Q06](../q06/README.md)).
- **B:** Prioritizing only $h$ turns A\* into Greedy Best-First Search, which is not optimal.
- **D:** Refusing to compare alternative paths prevents discovering cheaper routes like $S \to B \to A$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** **Admissible $h$ + reopening closed states** guarantees optimal graph A\*; **consistent $h$** guarantees optimal graph A\* *without* ever needing to reopen.
- **Concept Card:** [Card 05 — Admissibility vs Consistency (Monotonicity)](../../../Flashcards/ai/card-05/README.md)
- **Navigation:** [← Previous](../q13/README.md) • [All AI PYQs](../README.md) • [Next →](../q15/README.md)
