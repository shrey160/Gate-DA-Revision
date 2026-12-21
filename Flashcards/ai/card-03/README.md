# Card 03: Bidirectional Search

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M1 — Uninformed Search |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 3 |
| **Related Checkpoint(s)** | — *(see [Checkpoint Q1](../checkpoints/README.md#checkpoint-q1) & [Q2](../checkpoints/README.md#checkpoint-q2) for BFS/UCS foundations)* |
| **Cross-Subject Bridges** | Upstream: [Python & DSA Deck](../../python-dsa/README.md) (BFS, Hash Tables) |

## Front Prompt
How does **Bidirectional Search** cut exponential time dramatically, and what are its requirements?

## Core Card Content
**Why it works:** Running two simultaneous BFS searches — one **forward from Start** and one **backward from Goal** — stops as soon as the two frontiers intersect in the middle! Because $2 \cdot b^{d/2} \ll b^d$, searching half the depth twice is exponentially faster than searching full depth once.

- **Time & Space:** $O(b^{d/2})$ (e.g., for $b = 10, d = 6$: $2 \times 10^3 = 2{,}000$ vs $10^6 = 1{,}000{,}000$ nodes!)
- **Prerequisites:**
  - Requires an **explicit goal state** (hard if goals are only an abstract test like *"checkmate"*).
  - Requires **reversible actions** (ability to generate predecessors efficiently).
- **Space bottleneck:** At least one frontier must stay in a **hash table** in memory ($O(b^{d/2})$) so intersection checks take $O(1)$ time.

> **Exam Trap:** With **unequal edge weights**, stopping at the first node where forward and backward **UCS** frontiers meet is **NOT guaranteed optimal** — you must keep searching until the minimum frontier cost exceeds the best combined path found so far!

## Deeper Explanation
1. **Odd depth $d$:** If $d$ is odd, one frontier searches depth $\lceil d/2 \rceil$ and the other $\lfloor d/2 \rfloor$, still giving $O(b^{d/2})$ asymptotically.
2. **Why multiple goals break simplicity:** If there are $k$ explicit goals, you can connect them to a virtual single goal with 0-cost edges and run backward search. If goals are defined implicitly by a predicate (e.g., 8-Queens constraint satisfaction), backward predecessor generation is impractical.
3. **Why Bidirectional UCS needs a stricter stopping rule:**
   Suppose the forward search pops a node $x$ already reached by the backward search with combined cost $\mu = g_F(x) + g_B(x)$. There could still be a cheaper path passing through a different node $y$ where $g_F(y) + g_B(y) < \mu$. To guarantee optimality, continue until:
   $$\min_{u \in F} g_F(u) + \min_{v \in B} g_B(v) \ge \mu$$
   (or simply $\text{top}(F) \ge \mu$ when symmetric — note the stronger sum condition $\text{top}(F) + \text{top}(B) \ge \mu$ is sufficient and terminates earlier!).

## Simple Worked Example
Compare node expansions for **unidirectional BFS** vs **bidirectional BFS** when $b = 4$ and $d = 6$:
- **Standard BFS:** $O(4^6) = 4{,}096$ nodes at the goal level alone.
- **Bidirectional BFS:** $2 \times 4^{6/2} = 2 \times 4^3 = 2 \times 64 = \mathbf{128}$ nodes (a **$32\times$ reduction**!).

**Weighted-edge trap:**
Edges: $S \to X \; (10)$, $X \to G \; (10)$, $S \to Y \; (4)$, $Y \to G \; (4)$.
If forward and backward searches happen to meet at $X$ first with combined cost $10 + 10 = 20$ while $Y$ has $g_F(Y) = 4$ and $g_B(Y) = 4$ still in the frontiers, stopping immediately at $X$ would return $20$ instead of the optimal **$8$**! Since $4 + 4 = 8 < 20$, we must keep expanding.

## Practice & Cross-Links
- **Checkpoints:** *(Related BFS/UCS foundations: [Q1](../checkpoints/README.md#checkpoint-q1), [Q2](../checkpoints/README.md#checkpoint-q2))*
- **Related PYQs:** [Q03](../../../Pyqs/ai/q03/README.md), [Q05](../../../Pyqs/ai/q05/README.md), [Q06](../../../Pyqs/ai/q06/README.md), [Q08](../../../Pyqs/ai/q08/README.md)
- **Navigation:** [← Previous](../card-02/README.md) • [All AI Cards](../README.md) • [Next →](../card-04/README.md)
