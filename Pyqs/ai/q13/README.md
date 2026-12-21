# Q13: Heuristics & A\* (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q13` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 05 — Admissibility vs Consistency (Monotonicity)](../../../Flashcards/ai/card-05/README.md) |

## Question
Edges: `S→A:3`, `S→B:1`, `B→A:1`, `A→G:2`. Heuristics: $h(S)=0$, $h(A)=0$, $h(B)=3$, $h(G)=0$. A\* permanently closes expanded states (discarding improvements to closed states) and tests `G` on pop. What cost is returned?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `5`

First, verify $h$ is **admissible** but **inconsistent**:
- True optimal costs: $h^*(G)=0$, $h^*(A)=2$, $h^*(B)=3$, $h^*(S)=4$. Every node satisfies $h(n) \le h^*(n)$, so $h$ is admissible.
- Check consistency on edge $B \to A$: $h(B) = 3 \not\le c(B, A) + h(A) = 1 + 0 = 1$. So $h$ is **inconsistent**!

Now trace A\* with **permanent closing** (no reopening):

| Step | Popped `(node, g, f)` | Action / Generated | Open Set | Closed Set |
| :---: | :---: | :--- | :--- | :--- |
| Init | — | Insert `S(0, 0)` | `S(0, 0)` | $\emptyset$ |
| 1 | `S(0, 0)` | Close `S`; generate `A(3, 3)` and `B(1, 4)` | `A(3, 3)`, `B(1, 4)` | `{S}` |
| 2 | `A(3, 3)` | Close `A`; generate `G(5, 5)` | `B(1, 4)`, `G(5, 5)` | `{S, A}` |
| 3 | `B(1, 4)` | Close `B`; finds `A` at $g=1+1=2 < 3$, **DISCARDED** because `A` is closed! | `G(5, 5)` | `{S, A, B}` |
| 4 | `G(5, 5)` | **Goal popped — Return `5`!** | — | — |

The true optimal path is $S \to B \to A \to G$ with cost $1 + 1 + 2 = 4$, but because `A` was permanently closed when reached via the worse path $S \to A$ (cost 3), A\* returns the **suboptimal cost `5`**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Admissibility alone guarantees optimality in **tree** search, NOT in **graph** search with permanent closing—inconsistency ($h(B) > c(B,A)+h(A)$) breaks first-pop optimality unless closed nodes are reopened.
- **Concept Card:** [Card 05 — Admissibility vs Consistency (Monotonicity)](../../../Flashcards/ai/card-05/README.md)
- **Navigation:** [← Previous](../q12/README.md) • [All AI PYQs](../README.md) • [Next →](../q14/README.md)
