# Q12: Heuristics & A\* (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q12` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 04 — Greedy Best-First Search vs A\* Search](../../../Flashcards/ai/card-04/README.md) |

## Question
Edges: `S→A:2`, `S→B:1`, `B→A:0.5`, `A→G:2`, `B→G:10`. A\* uses $h(S)=3.5$, $h(A)=2$, $h(B)=2.5$, $h(G)=0$, best-$g$ relaxation, and valid goal-pop stopping. What is its returned path cost?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3.5`

Trace A\* using $f(n) = g(n) + h(n)$:

| Step | Popped `(node, g, f)` | Relaxations / Enqueues | Open Set `(node: g, f)` |
| :---: | :---: | :--- | :--- |
| Init | — | `S`: $g=0, f=0+3.5=3.5$ | `S(0, 3.5)` |
| 1 | `S(0, 3.5)` | `A`: $g=2, f=2+2=4$<br>`B`: $g=1, f=1+2.5=3.5$ | `B(1, 3.5)`, `A(2, 4)` |
| 2 | `B(1, 3.5)` | `A`: $g=1+0.5=1.5, f=1.5+2=3.5$ (improves `A`!)<br>`G`: $g=1+10=11, f=11+0=11$ | `A(1.5, 3.5)`, `G(11, 11)` |
| 3 | `A(1.5, 3.5)` | `G`: $g=1.5+2=3.5, f=3.5+0=3.5$ (improves `G`!) | `G(3.5, 3.5)` |
| 4 | `G(3.5, 3.5)` | **Goal popped — Terminate!** | — |

Returned optimal path: $S \to B \to A \to G$ with cost $1 + 0.5 + 2 = 3.5$.

*(Notice $h$ is exact here—$h(S)=3.5=h^*(S)$, $h(B)=2.5=h^*(B)$, $h(A)=2=h^*(A)$—so every expanded node has $f = 3.5$ and A\* walks straight down the optimal path.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A\* orders its priority queue by $f(n) = g(n) + h(n)$ and stops when a valid **goal is popped** (not when `G` is first generated at `11`).
- **Concept Card:** [Card 04 — Greedy Best-First Search vs A\* Search](../../../Flashcards/ai/card-04/README.md)
- **Navigation:** [← Previous](../q11/README.md) • [All AI PYQs](../README.md) • [Next →](../q13/README.md)
