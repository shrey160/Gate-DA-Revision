# Card 01: State-Space Search & Four Evaluation Criteria

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M1 — Uninformed Search |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | [Checkpoint Q1](../checkpoints/README.md#checkpoint-q1), [Checkpoint Q2](../checkpoints/README.md#checkpoint-q2) |
| **Cross-Subject Bridges** | Upstream: [Python & DSA Deck](../../python-dsa/README.md) (Graphs, Queues, Stacks, Heaps) |

## Front Prompt
Define the 4 properties used to evaluate search algorithms, and contrast **Tree-Search** vs **Graph-Search**.

## Core Card Content
**Why it works:** Any problem-solving agent searches a graph of states linked by actions. Because search trees can grow exponentially, we measure algorithms by **branching factor $b$**, **shallowest goal depth $d$**, and **maximum path depth $m$** (which can be $\infty$ if cycles exist).

- **Completeness:** Guaranteed to find a solution if at least one exists.
- **Optimality:** Guaranteed to find the lowest-path-cost solution.
- **Time Complexity:** Number of nodes generated/expanded.
- **Space Complexity:** Max nodes stored in memory (**frontier + explored set**).
- **Tree-Search vs Graph-Search:**
  - **Tree-Search** never remembers visited states (can loop infinitely on cycles!).
  - **Graph-Search** maintains a **Closed / Explored set** to avoid re-expanding repeated states, at the cost of extra memory.

> **Exam Trap:** Always check **when the goal test runs**! In BFS (unit costs), testing on generation is safe; in **UCS** and **A\***, you must apply the goal test **only when a node is popped from the priority queue**, never when first generated (a cheaper path may still be in the frontier).

## Deeper Explanation
A **state** must encode *all* information needed to determine legal future actions and costs (Markov property of planning). If you omit a key variable—such as whether a robot holds a door key—two genuinely different situations collapse into the same state, breaking completeness or optimality.

**Tree-Search vs. Graph-Search subtleties:**
- A **search tree node** is distinct from a **state**: a node stores `(state, parent, action, path_cost g(n), depth)`. Multiple nodes in the frontier can represent the same state reached via different paths.
- In Graph-Search, keeping an **explored set** (typically a hash set) ensures each state is expanded at most once—*provided* the algorithm guarantees that the first time a state is popped from the frontier, it is reached via an optimal path (true for BFS with equal step costs, UCS with nonnegative step costs, and A\* with a consistent heuristic).
- If a cheaper path to an already-frontier node is found before it is popped, **relax** (update) its cost and parent (or insert a better copy and skip stale popped entries).

**Goal-test timing:**
- Testing on generation works for **BFS with uniform step costs** because nodes are generated in non-decreasing order of depth.
- Testing on generation **fails** for **UCS** and **A\*** whenever step costs differ: the first edge reaching $G$ may be an expensive shortcut, while a multi-hop path sitting in the priority queue has lower total cost.

## Simple Worked Example
Suppose a graph has edges $S \to G \; (10)$, $S \to A \; (2)$, $A \to G \; (3)$.

- **Goal test on generation (WRONG for UCS):**
  1. Pop $S(0)$; generate $G(10)$ and $A(2)$.
  2. Immediately return $G$ with cost **10** (suboptimal!).
- **Goal test on pop (CORRECT for UCS):**
  1. Pop $S(0)$; frontier is $\{A(2), G(10)\}$.
  2. Pop $A(2)$ (not a goal); generate $G$ with cost $2 + 3 = 5$, updating frontier to $\{G(5)\}$.
  3. Pop $G(5)$ → Goal! Return optimal cost **5**.

## Practice & Cross-Links
- **Checkpoints:** [Q1](../checkpoints/README.md#checkpoint-q1), [Q2](../checkpoints/README.md#checkpoint-q2)
- **Related PYQs:** [Q01](../../../Pyqs/ai/q01/README.md), [Q02](../../../Pyqs/ai/q02/README.md), [Q03](../../../Pyqs/ai/q03/README.md), [Q04](../../../Pyqs/ai/q04/README.md), [Q06](../../../Pyqs/ai/q06/README.md)
- **Navigation:** [All AI Cards](../README.md) • [Next →](../card-02/README.md)
