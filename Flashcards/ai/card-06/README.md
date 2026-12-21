# Card 06: Heuristic Dominance, Relaxed Problems & Combining Heuristics

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M2 — Informed Search |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | [Checkpoint Q5](../checkpoints/README.md#checkpoint-q5) |
| **Cross-Subject Bridges** | Upstream: [Python & DSA Deck](../../python-dsa/README.md) (Grid/Graph Shortest Paths) |

## Front Prompt
What does it mean for **$h_2$ to dominate $h_1$**, how do we invent admissible heuristics, and how should we combine two admissible heuristics?

## Core Card Content
**Why it works:** Closer to $h^*(n)$ without going over means sharper guidance! If $h_2$ is strictly higher than $h_1$ (while still admissible), A\* using $h_2$ prunes away suboptimal subtrees earlier and never expands more nodes than $h_1$ (modulo tie-breaking at $f = C^*$).

- **Dominance:** $h_2(n) \ge h_1(n) \quad \forall n$ (both admissible)
- **Best valid combination:** $h(n) = \max(h_1(n), h_2(n))$
- **Relaxed problems:** Dropping constraints from a problem produces a relaxed problem whose exact optimal cost is **automatically an admissible AND consistent heuristic** for the original problem!
- **Classic 8-Puzzle example:**
  - $h_1$ = **Misplaced Tiles** (tiles can teleport anywhere)
  - $h_2$ = **Manhattan Distance** (tiles can slide through other tiles)
  - Since every misplaced tile is at least 1 step away, $h_2(n) \ge h_1(n)$ everywhere — **Manhattan dominates Misplaced Tiles!**
- **Combining heuristics:**
  - $\max(h_1, h_2)$ is **always admissible** (and **consistent** if both are) and dominates both.
  - $h_1 + h_2$ is **generally inadmissible** (unless computed on **disjoint subproblems** like disjoint pattern databases).

> **Exam Trap:** A\* expands **every** node with $f(n) < C^*$, **some** nodes with $f(n) = C^*$, and **zero** nodes with $f(n) > C^*$ (when $h$ is consistent).

## Deeper Explanation
1. **Proof that $\max(h_1, h_2)$ preserves consistency:**
   If $h_1(u) \le c(u, v) + h_1(v)$ and $h_2(u) \le c(u, v) + h_2(v)$, then:
   $$\max(h_1(u), h_2(u)) \le c(u, v) + \max(h_1(v), h_2(v)).$$
   So taking the pointwise maximum preserves **both** admissibility and consistency!
2. **Why Manhattan distance can become INADMISSIBLE when actions change:** In a 4-neighbour grid (no diagonals, unit cost), Manhattan distance $|x_1 - x_2| + |y_1 - y_2|$ is exact. If diagonal moves of cost $1$ are allowed, Manhattan distance gives $2$ for a diagonal neighbour whose true cost $h^* = 1$ — **violating admissibility!** (Use Chebyshev distance $\max(|\Delta x|, |\Delta y|)$ instead.)
3. **Average heuristic $h_{\text{avg}} = \frac{h_1 + h_2}{2}$:** Admissible (bounded above by $\max(h_1, h_2) \le h^*$), but strictly weaker than $\max(h_1, h_2)$ whenever $h_1(n) \ne h_2(n)$.
4. **Effective branching factor $b^*$:** A stronger dominating heuristic lowers $b^*$ closer to $1$ (ideal heuristic $h = h^*$ gives $b^* \approx 1$, walking straight to the goal).

## Simple Worked Example
Compare **Misplaced Tiles ($h_1$)** vs **Manhattan Distance ($h_2$)** on an 8-puzzle state where tile `1` is at `(2, 2)` instead of `(0, 0)`, and all other tiles are in their goal positions (ignoring swap parity for simplicity):
- $h_1$ = **1** (only tile `1` is misplaced).
- $h_2$ = $|2 - 0| + |2 - 0| = \mathbf{4}$ moves.
- Clearly $h_2(n) = 4 \ge h_1(n) = 1$, and $h_2$ is far closer to $h^*$.

Now check combining two admissible heuristics at a node where $h^* = 10$, $h_1 = 6$, and $h_2 = 8$:
- $h_{\max} = \max(6, 8) = \mathbf{8} \le 10$ (admissible, strongest!)
- $h_{\text{avg}} = (6 + 8)/2 = 7 \le 10$ (admissible, weaker than $h_{\max}$)
- $h_{\text{sum}} = 6 + 8 = 14 > 10$ (**inadmissible — overestimates $h^*$!**)

## Practice & Cross-Links
- **Checkpoints:** [Q5](../checkpoints/README.md#checkpoint-q5)
- **Related PYQs:** [Q09](../../../Pyqs/ai/q09/README.md), [Q10](../../../Pyqs/ai/q10/README.md), [Q11](../../../Pyqs/ai/q11/README.md), [Q12](../../../Pyqs/ai/q12/README.md)
- **Navigation:** [← Previous](../card-05/README.md) • [All AI Cards](../README.md) • [Next →](../card-07/README.md)
