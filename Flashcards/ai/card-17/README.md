# Card 17: Bayesian Networks: Factorization & Parameter Counting

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M6 — Reasoning Under Uncertainty |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 12 |
| **Related Checkpoint(s)** | [Checkpoint Q14](../checkpoints/README.md#checkpoint-q14) |
| **Cross-Subject Bridges** | Upstream: [Maths Card 03 (`maths`)](../../maths/card-03/README.md) (Chain Rule, Bayes, Independence) • Sibling: [ML Card 08 (`ml`)](../../ml/card-08/README.md) (Naive Bayes as a Star BN) |

## Front Prompt
How does a **Bayesian Network** compactly represent a full joint distribution, and how do you count its **independent parameters**?

## Core Card Content
**Why it works:** A full joint table over $n$ binary variables needs $2^n - 1$ probabilities (exponential!). A **Bayesian Network (DAG)** exploits conditional independence: each node depends **only on its direct parents**, slashing parameters from exponential to linear in $n$ when in-degree $k$ is small!

- **Joint Factorization:**
  $$P(X_1, X_2, \dots, X_n) = \prod_{i=1}^{n} P(X_i \mid \text{Parents}(X_i))$$
- **Independent CPT parameters:**
  - Binary node with $k$ binary parents: **$2^k$**
  - General node (domain size $d_i$) with parents $\text{Pa}(i)$: **$(d_i - 1) \cdot \prod_{p \in \text{Pa}(i)} d_p$**
- **Local Markov Property:** Every node $X_i$ is conditionally independent of all its **non-descendants** given its direct $\text{Parents}(X_i)$.
- **DAG requirement:** Must be **acyclic**! Cycles break the chain-rule factorization and can yield inconsistent probabilities.
- **Topological ordering:** Numbering nodes so parents precede children guarantees:
  $$P(X_i \mid X_1, \dots, X_{i-1}) = P(X_i \mid \text{Parents}(X_i))$$

> **Exam Trap:** For a **binary root node** ($k = 0$ parents), its CPT has **$2^0 = 1$ independent parameter** (NOT $2$, since $P(F) = 1 - P(T)$). Don't forget to subtract $1$ per row!

## Deeper Explanation
1. **Why every row loses 1 parameter:** Each parent configuration defines a valid probability distribution over the child's $d_i$ values that must sum to $1$, so the last probability is completely determined by the first $d_i - 1$.
2. **Naive Bayes is a Bayesian Network!** A Naive Bayes classifier $Y \to X_1, Y \to X_2, \dots, Y \to X_m$ is simply a star-shaped BN asserting conditional independence of features given class $Y$. For $m$ binary features and binary $Y$, it needs only $1 + 2m$ parameters instead of $2^{m+1} - 1$!
3. **Full joint evaluation from CPTs:** To compute the probability of any complete assignment (e.g., $P(a, b, \neg c)$), simply multiply one CPT lookup per node, remembering $P(\neg x \mid \text{pa}) = 1 - P(x \mid \text{pa})$.
4. **Non-binary example check:** If node $X$ has $d_X = 3$ values and two parents $A$ ($d_A = 2$) and $B$ ($d_B = 4$), then $X$'s CPT has $2 \times 4 = 8$ rows, each with $3 - 1 = 2$ free parameters → $2 \times 8 = 16$ independent parameters.

## Simple Worked Example
Consider the binary fork network **$A \to B$, $A \to C$** with CPT values:
$P(a) = 0.2, \quad P(b \mid a) = 0.8, \quad P(c \mid a) = 0.6$.

1. **Factorization:** $P(A, B, C) = P(A)\,P(B \mid A)\,P(C \mid A)$.
2. **Independent parameter count:**
   - $A$ ($k = 0$): $2^0 = 1$
   - $B$ ($k = 1$): $2^1 = 2$
   - $C$ ($k = 1$): $2^1 = 2$
   - **Total = $1 + 2 + 2 = 5$** (vs $2^3 - 1 = 7$ for the full joint table!).
3. **Compute $P(a, b, \neg c)$:**
   $$P(a, b, \neg c) = P(a) \cdot P(b \mid a) \cdot P(\neg c \mid a) = 0.2 \times 0.8 \times (1 - 0.6) = 0.2 \times 0.8 \times 0.4 = \mathbf{0.064}$$

## Practice & Cross-Links
- **Checkpoints:** [Q14](../checkpoints/README.md#checkpoint-q14)
- **Related PYQs:** [Q35](../../../Pyqs/ai/q35/README.md), [Q36](../../../Pyqs/ai/q36/README.md), [Q39](../../../Pyqs/ai/q39/README.md)
- **Navigation:** [← Previous](../card-16/README.md) • [All AI Cards](../README.md) • [Next →](../card-18/README.md)
