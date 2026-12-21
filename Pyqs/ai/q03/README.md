# Q03: State Spaces & BFS (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q03` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md) |

## Question
With equal positive edge costs, finite branching, and a goal at finite depth, which guarantee applies to ordinary BFS?

- **A.** It always uses only constant memory.
- **B.** It is least-cost even if arbitrary positive edge costs replace the equal costs.
- **C.** It finds a least-cost solution under the stated equal-cost assumptions.
- **D.** It always expands fewer nodes than DFS.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** — It finds a least-cost solution under the stated equal-cost assumptions.

BFS explores the state space strictly level by level (depth $0$, then depth $1$, depth $2$, $\dots$). With finite branching factor $b$ and a goal at finite depth $d$, it is guaranteed to find a **shallowest** goal. When all step costs are equal and positive ($c > 0$), path cost is simply $c \cdot \text{depth}$, so the shallowest goal is also a **least-cost** (optimal) solution.

Why the other options are incorrect:
- **A:** BFS stores the frontier in memory, which grows exponentially as $O(b^d)$—not constant memory.
- **B:** With arbitrary positive edge costs, a deeper path with cheaper edges can beat a shallower path; **UCS** is required instead of BFS.
- **D:** DFS can get lucky and reach a goal early on the leftmost branch, expanding far fewer nodes than BFS.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** BFS guarantees *shallowest* goal; that equals *least-cost* only when all step costs are equal (or non-decreasing function of depth).
- **Concept Card:** [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md)
- **Navigation:** [← Previous](../q02/README.md) • [All AI PYQs](../README.md) • [Next →](../q04/README.md)
