# Card 20: Exact Inference: Enumeration vs Variable Elimination (VE)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M6 — Reasoning Under Uncertainty |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 13 |
| **Related Checkpoint(s)** | [Checkpoint Q16](../checkpoints/README.md#checkpoint-q16) |
| **Cross-Subject Bridges** | Upstream: [Maths Card 03 (`maths`)](../../maths/card-03/README.md) (Total Probability, Marginalization & Bayes) |

## Front Prompt
How does **Variable Elimination (VE)** avoid the exponential redundant work of Enumeration, and what determines VE's complexity?

## Core Card Content
**Why it works:** Computing $P(Q \mid e) = \alpha \sum_h P(Q, e, h)$ by naive enumeration recomputes the same sub-sums exponentially many times. **Variable Elimination (VE)** uses **dynamic programming**: it pushes sums inward past factors that don't mention the hidden variable, multiplying and summing out one hidden variable at a time!

- **Two VE Operations:**
  1. **Pointwise Product:** $f_1(A, B) \times f_2(B, C) \to f_3(A, B, C)$
  2. **Sum-Out (Marginalize):** $f_4(A, C) = \sum_B f_3(A, B, C)$
- **VE Steps:**
  1. **Restrict** CPTs to observed evidence $e$.
  2. **Drop irrelevant nodes** (any leaf node not in Query or Evidence — i.e., **non-ancestors of $Q \cup E$**!).
  3. For each hidden variable $H$ in the elimination order, **multiply all factors containing $H$** and **sum $H$ out**.
  4. **Multiply remaining factors** and **normalize** ($\alpha$).
- **Complexity:** Exponential in the size of the **largest intermediate factor created** (controlled by the graph's **treewidth** and elimination ordering).
  - For **singly connected networks (polytrees** — at most one undirected path between any two nodes), VE runs in **linear time**!
  - For general **multiply connected DAGs**, exact inference is **#P-hard (NP-hard)**.

> **Exam Trap:** Elimination order does **NOT** change the final answer, **but a bad order can blow up intermediate factor sizes exponentially!** Heuristic: eliminate variables that create the smallest factor first (**min-fill / min-degree**).

## Deeper Explanation
1. **Factor size calculation:** If a dense factor has scope $(X_1, \dots, X_k)$ with cardinalities $(d_1, \dots, d_k)$, it contains $\prod_{j=1}^k d_j$ entries. Summing out $X_j$ divides the entry count by $d_j$.
2. **Never sum out a query variable!** Only hidden (non-query, non-evidence) variables are eliminated. If $P(e) = 0$ (zero final normalizer), the conditional posterior $P(Q \mid e)$ is undefined.
3. **Why non-ancestors of $Q \cup E$ vanish automatically:** Any unobserved leaf node $L \notin Q \cup E$ sums to $\sum_l P(l \mid \text{Pa}(L)) = 1$ immediately — cascading upward until only ancestors of $Q \cup E$ remain!
4. **Dramatic effect of elimination ordering:** Consider binary $H$ with four binary children $L_1, L_2, L_3, L_4$ and query $P(L_1)$ (no evidence).
   - If you prune irrelevant leaves $L_2, L_3, L_4$ first, every factor has at most $2^2 = 4$ entries!
   - If you naively eliminate $H$ *first* without pruning, joining all 5 factors creates scope $(H, L_1, L_2, L_3, L_4)$ with **$2^5 = 32$ entries** (see [Q47](../../../Pyqs/ai/q47/README.md)).

## Simple Worked Example
Binary chain **$X \to Y \to Z$** with CPTs:
$P(x) = 0.4$, $P(y \mid x) = 0.7$, $P(y \mid \neg x) = 0.2$, $P(z \mid y) = 0.9$, $P(z \mid \neg y) = 0.1$.
**Query:** Compute $P(x \mid z)$ by eliminating $Y$.

1. **Restrict** $P(Z \mid Y)$ to evidence $Z = z$: $f_Z(y) = 0.9$, $f_Z(\neg y) = 0.1$.
2. **Multiply all factors mentioning $Y$** ($f_Y(X, Y) \times f_Z(Y)$) and **sum out $Y$** to get $f_1(X) = P(z \mid X)$:
   - $f_1(x) = P(y \mid x)\,P(z \mid y) + P(\neg y \mid x)\,P(z \mid \neg y) = 0.7(0.9) + 0.3(0.1) = 0.63 + 0.03 = 0.66$.
   - $f_1(\neg x) = P(y \mid \neg x)\,P(z \mid y) + P(\neg y \mid \neg x)\,P(z \mid \neg y) = 0.2(0.9) + 0.8(0.1) = 0.18 + 0.08 = 0.26$.
3. **Multiply remaining factors** $P(X) \times f_1(X)$:
   - Unnormalized $F(x) = 0.4 \times 0.66 = 0.264$.
   - Unnormalized $F(\neg x) = 0.6 \times 0.26 = 0.156$.
4. **Normalize:**
   - Normalizer $P(z) = 0.264 + 0.156 = 0.420$.
   - $P(x \mid z) = \frac{0.264}{0.420} = \frac{22}{35} \approx \mathbf{0.629}$.

## Practice & Cross-Links
- **Checkpoints:** [Q16](../checkpoints/README.md#checkpoint-q16)
- **Related PYQs:** [Q41](../../../Pyqs/ai/q41/README.md), [Q42](../../../Pyqs/ai/q42/README.md), [Q45](../../../Pyqs/ai/q45/README.md), [Q46](../../../Pyqs/ai/q46/README.md), [Q47](../../../Pyqs/ai/q47/README.md)
- **Navigation:** [← Previous](../card-19/README.md) • [All AI Cards](../README.md) • [Next →](../card-21/README.md)
