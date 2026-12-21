# Card 04: Greedy Best-First Search vs A\* Search

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M2 — Informed Search |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q3](../checkpoints/README.md#checkpoint-q3) |
| **Cross-Subject Bridges** | Upstream: [Python & DSA Deck](../../python-dsa/README.md) (Min-Heap / Priority Queue, Dijkstra) |

## Front Prompt
Contrast the evaluation function $f(n)$ of **Greedy Best-First Search** and **A\* Search**, and explain why Greedy fails optimality.

## Core Card Content
**Why it works:** A heuristic $h(n)$ estimates the remaining cost from $n$ to a goal ($h(\text{goal}) = 0$). **Greedy Best-First** chases the node that looks closest right now ($f(n) = h(n)$), ignoring how expensive it was to get there — so it often takes long detours! **A\*** balances past actual cost $g(n)$ with estimated future cost $h(n)$.

- **Greedy Best-First:** $f(n) = h(n)$
- **A\* Search:** $f(n) = g(n) + h(n)$ = estimated total cost of cheapest path through $n$
- **Greedy Best-First properties:** Incomplete in Tree-Search (can cycle); complete in finite Graph-Search; **NOT optimal**; worst-case time & space $O(b^m)$.
- **A\* Search properties:** Complete (if finite $b$ and step costs $\ge \varepsilon > 0$) and **optimally efficient** (no other optimal algorithm with the same consistent heuristic expands fewer nodes!).
- **Special cases of A\*:**
  - Setting **$h(n) = 0$** reduces A\* to **UCS** (Dijkstra).
  - Setting **$g(n) = 0$** reduces A\* to **Greedy Best-First**.

> **Exam Trap:** A\*'s main bottleneck in practice is **memory** (not time), because it keeps all generated nodes in RAM ($O(b^d)$ worst-case space).

## Deeper Explanation
1. **Why Greedy fails optimality:** It behaves like a driver who picks the road heading straightest toward the city without noticing a 50 km toll road detour behind them. Because $g(n)$ is completely ignored, Greedy commits to paths with tiny $h(n)$ even when $g(n)$ is huge.
2. **What "optimally efficient" means precisely:** Any other optimal algorithm guaranteed to find the optimal path given the same consistent heuristic $h$ must expand every node with $f(n) < C^*$ (otherwise an adversarial graph could hide a cheaper goal behind an unexpanded node). A\* expands only nodes with $f(n) < C^*$ and some with $f(n) = C^*$, **never** any node with $f(n) > C^*$.
3. **Worst-case A\* complexity:** If the heuristic is poor (e.g., constant $h(n) = 0$ or large relative error), A\* degrades to exponential time and space $O(b^d)$ (or $O(b^{1 + \lfloor C^*/\varepsilon \rfloor})$ for unequal step costs).
4. **Goal-test rule:** Just like UCS, **A\* must test the goal on pop from the priority queue, never on generation.**

## Simple Worked Example
Graph edges: $S \to A \; (1)$, $S \to B \; (10)$, $A \to G \; (2)$, $B \to G \; (1)$.
Heuristics: $h(S) = 3$, $h(A) = 2$, $h(B) = 1$, $h(G) = 0$.

- **Greedy Best-First ($f = h$):**
  1. Pop $S$ ($h = 3$) → Frontier: $A(2), B(1)$.
  2. Pop $B$ ($h = 1$) → Generates $G(0)$.
  3. Pop $G(0)$ → Returns path $S \to B \to G$, cost = **11** (suboptimal!).
- **A\* Search ($f = g + h$):**
  1. Pop $S$ ($f = 0 + 3 = 3$) → Frontier: $A(1 + 2 = 3), B(10 + 1 = 11)$.
  2. Pop $A$ ($f = 3$) → Generates $G(3 + 0 = 3)$.
  3. Pop $G$ ($f = 3$) → Returns path $S \to A \to G$, optimal cost = **3**!

## Practice & Cross-Links
- **Checkpoints:** [Q3](../checkpoints/README.md#checkpoint-q3)
- **Related PYQs:** [Q09](../../../Pyqs/ai/q09/README.md), [Q10](../../../Pyqs/ai/q10/README.md), [Q12](../../../Pyqs/ai/q12/README.md), [Q13](../../../Pyqs/ai/q13/README.md)
- **Navigation:** [← Previous](../card-03/README.md) • [All AI Cards](../README.md) • [Next →](../card-05/README.md)
