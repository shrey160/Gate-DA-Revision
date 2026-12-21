# Card 19: Markov Blanket

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M6 — Reasoning Under Uncertainty |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 13 |
| **Related Checkpoint(s)** | [Checkpoint Q15](../checkpoints/README.md#checkpoint-q15) |
| **Cross-Subject Bridges** | Upstream: [Maths Card 03 (`maths`)](../../maths/card-03/README.md) (Conditional Independence) |

## Front Prompt
Define the **Markov Blanket $\text{MB}(X)$** of a node $X$ in a Bayesian Network, and explain why **co-parents** must be included.

## Core Card Content
**Why it works:** The **Markov Blanket** is the minimal set of nodes that completely shields $X$ from the rest of the entire network — once you observe $\text{MB}(X)$, no other node anywhere in the DAG adds any information about $X$!

$$\text{MB}(X) = \text{Parents}(X) \;\cup\; \text{Children}(X) \;\cup\; \text{Co-Parents}(X) \;\implies\; X \perp \text{All Other Nodes} \mid \text{MB}(X)$$

- **Why Co-Parents (other parents of $X$'s children) are required:** Because observing a child $C$ of $X$ activates the collider $X \to C \leftarrow \text{CoParent}$ (*explaining away!*), so we must also condition on $C$'s other parents to block that newly opened path!
- **Role in Gibbs Sampling:** When resampling $X$ in Gibbs sampling:
  $$P(X \mid \text{all other vars}) = P(X \mid \text{MB}(X)) \propto P(X \mid \text{Pa}(X)) \prod_{Y \in \text{Ch}(X)} P(Y \mid \text{Pa}(Y))$$

> **Exam Trap:** Do **NOT** confuse the **Local Markov Property** ($X \perp \text{Non-Descendants} \mid \text{Parents}(X)$) with the **Markov Blanket** ($X \perp \text{All Other Nodes} \mid \text{Pa} \cup \text{Ch} \cup \text{Co-Pa}$).

## Deeper Explanation
1. **Algebraic proof of the Gibbs proportionality formula:** Start with the full joint $P(X, X_{-X}) = \prod_i P(X_i \mid \text{Pa}(X_i))$. When conditioning on all other variables $X_{-X}$, every factor that does **not** mention $X$ is a positive constant independent of $X$ and gets absorbed into the normalizing constant $\alpha$! The *only* factors that mention $X$ are:
   - $X$'s own CPT: $P(X \mid \text{Pa}(X))$
   - Each child $Y$'s CPT: $P(Y \mid \text{Pa}(Y))$ (which depends on $X$ **and** $Y$'s other parents — i.e., $X$'s co-parents!).
2. **Who is NOT in $\text{MB}(X)$?**
   - Grandparents of $X$ (blocked by $\text{Pa}(X)$).
   - Grandchildren of $X$ (blocked by $\text{Ch}(X)$).
   - Siblings of $X$ — *unless* they happen to share a child with $X$ (otherwise blocked by $\text{Pa}(X)$).
   - Parents of $X$'s co-parents (blocked by the co-parents themselves).
3. **Graph interpretation (Moral Graph):** Connect every pair of co-parents with an undirected edge and drop all edge directions — $\text{MB}(X)$ is simply the immediate neighbor set of $X$ in the moralized graph!

## Simple Worked Example
Consider the DAG: $A \to X$, $X \to Y$, $B \to Y$, $Y \to Z$, $G \to A$.

1. **Find $\text{MB}(X)$:**
   - $\text{Parents}(X) = \{A\}$
   - $\text{Children}(X) = \{Y\}$
   - $\text{Co-Parents}(X)$ (other parents of $Y$) $= \{B\}$
   - **$\text{MB}(X) = \{A, Y, B\}$** *(neither grandparent $G$ nor grandchild $Z$ is included!)*.
2. **Check Gibbs update formula** on the binary fork $A \to B, A \to C$ with $P(a)=0.2, P(b \mid a)=0.8, P(c \mid a)=0.6, P(b \mid \neg a)=0.1, P(c \mid \neg a)=0.3$ and evidence $b = T, c = T$:
   - $\text{MB}(A) = \{B, C\}$.
   - Unnormalized score for $a$: $P(a)\,P(b \mid a)\,P(c \mid a) = 0.2 \times 0.8 \times 0.6 = 0.096$.
   - Unnormalized score for $\neg a$: $P(\neg a)\,P(b \mid \neg a)\,P(c \mid \neg a) = 0.8 \times 0.1 \times 0.3 = 0.024$.
   - Normalize: $P(a \mid b, c) = \frac{0.096}{0.096 + 0.024} = \frac{0.096}{0.120} = \mathbf{0.8}$.

## Practice & Cross-Links
- **Checkpoints:** [Q15](../checkpoints/README.md#checkpoint-q15)
- **Related PYQs:** [Q55](../../../Pyqs/ai/q55/README.md), [Q56](../../../Pyqs/ai/q56/README.md), [Q57](../../../Pyqs/ai/q57/README.md)
- **Navigation:** [← Previous](../card-18/README.md) • [All AI Cards](../README.md) • [Next →](../card-20/README.md)
