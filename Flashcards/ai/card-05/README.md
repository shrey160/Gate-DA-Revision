# Card 05: Admissibility vs Consistency (Monotonicity)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M2 — Informed Search |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q4](../checkpoints/README.md#checkpoint-q4) |
| **Cross-Subject Bridges** | Upstream: [Python & DSA Deck](../../python-dsa/README.md) (Shortest Paths / Triangle Inequality) |

## Front Prompt
State the exact inequalities for **Admissibility** and **Consistency**, how they relate, and when A\* is optimal in **Tree** vs **Graph** search.

## Core Card Content
**Why it works:** An **admissible** heuristic is optimistic — it never overestimates the true remaining cost $h^*(n)$, so a true optimal path can never look worse than a suboptimal goal! A **consistent** heuristic obeys the triangle inequality on every edge, guaranteeing that $f(n)$ never decreases along any path.

- **Admissible:** $0 \le h(n) \le h^*(n) \quad \forall n$
- **Consistent (Monotonic):** $h(n) \le c(n, a, n') + h(n')$ and $h(\text{goal}) = 0$
- **Implication (one-way!):** Every **consistent** heuristic is **admissible** (proved by induction along an optimal path), **but** an admissible heuristic is **NOT** necessarily consistent!
- **Tree-A\* optimality:** Requires **only Admissibility**.
- **Graph-A\* optimality (without re-opening closed nodes):** Requires **Consistency**! Why? Because consistency guarantees:
  $$f(n') = g(n') + h(n') = g(n) + c(n, a, n') + h(n') \ge g(n) + h(n) = f(n)$$
  (monotonic non-decreasing $f$), so the first time Graph-A\* pops any node $n$, its $g(n)$ is already optimal!

> **Exam Trap:** If a heuristic is **admissible but inconsistent**, Graph-A\* can fail optimality **unless** it allows **re-opening already-closed nodes** when a cheaper path to them is discovered later!

## Deeper Explanation
1. **Proof that Consistency $\implies$ Admissibility (by induction on optimal steps to goal):**
   - *Base case ($k = 0$):* $n = \text{goal}$, so $h(\text{goal}) = 0 = h^*(\text{goal})$.
   - *Inductive step:* Let the first step on an optimal path from $n$ be $n \xrightarrow{a} n'$, so $h^*(n) = c(n, a, n') + h^*(n')$. By consistency and the inductive hypothesis:
     $$h(n) \le c(n, a, n') + h(n') \le c(n, a, n') + h^*(n') = h^*(n).$$
2. **Checking consistency quickly in GATE questions:** Test *every directed edge* $(u, v)$ in the graph: check if $h(u) - h(v) \le c(u, v)$. Even **one** violating edge disqualifies consistency!
3. **Why non-monotonicity hurts Graph-A\* without reopening:** Suppose node $A$ is popped early via a high-$g$, low-$h$ path and permanently placed in `Closed`. Later, a low-$g$, high-$h$ path pops node $B$ and discovers a strictly cheaper path to $A$. Without reopening `Closed`, $A$ never gets re-expanded with its improved $g(A)$, leaving the suboptimal goal path intact (see [Q13](../../../Pyqs/ai/q13/README.md) & [Q14](../../../Pyqs/ai/q14/README.md)!).
4. **How Pathmax fixes it locally:** Setting $f(n') = \max(f(n), g(n') + h(n'))$ forces monotonic $f$ along paths, though standard Graph-A\* with **reopening** is the textbook fix taught in GATE.

## Simple Worked Example
Graph: $S \to A \; (3)$, $S \to B \; (1)$, $B \to A \; (1)$, $A \to G \; (2)$.
Heuristics: $h(S) = 0, \; h(A) = 0, \; h(B) = 3, \; h(G) = 0$.

- **True costs $h^*$:** $h^*(G) = 0, \; h^*(A) = 2, \; h^*(B) = 3, \; h^*(S) = 4$.
- **Admissible?** Yes! ($0 \le 4, \; 0 \le 2, \; 3 \le 3, \; 0 \le 0$.)
- **Consistent?** Check edge $B \to A$: $h(B) = 3 \le c(B, A) + h(A) = 1 + 0 = 1$ → **FALSE!**
- **Graph-A\* without reopening:**
  1. Pop $S(0)$ → Frontier: $A(3+0=3), B(1+3=4)$.
  2. Pop & close $A(3)$ → Generates $G(5+0=5)$.
  3. Pop $B(4)$ → Discovers $g(A) = 1 + 1 = 2 < 3$, but $A$ is **closed and discarded!**
  4. Pop $G(5)$ → Returns suboptimal cost **5** instead of optimal **4** ($S \to B \to A \to G$).
- **Fix:** Allow reopening closed node $A$ when $g(A)$ drops from $3$ to $2$ → generates $G(4)$, optimal!

## Practice & Cross-Links
- **Checkpoints:** [Q4](../checkpoints/README.md#checkpoint-q4)
- **Related PYQs:** [Q10](../../../Pyqs/ai/q10/README.md), [Q11](../../../Pyqs/ai/q11/README.md), [Q12](../../../Pyqs/ai/q12/README.md), [Q13](../../../Pyqs/ai/q13/README.md), [Q14](../../../Pyqs/ai/q14/README.md)
- **Navigation:** [← Previous](../card-04/README.md) • [All AI Cards](../README.md) • [Next →](../card-06/README.md)
