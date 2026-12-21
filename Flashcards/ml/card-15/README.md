# Card 15: Overfitting in Decision Trees & Pruning

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M5 — Decision Trees, Impurity Criteria & Pruning |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 11 |
| **Related Checkpoint(s)** | — *(See [Q9](../checkpoints/README.md#checkpoint-q9)–[Q10](../checkpoints/README.md#checkpoint-q10) for split mechanics)* |
| **Cross-Subject Bridges** | Upstream: [Card 13](../card-13/README.md), [Card 14](../card-14/README.md) • Downstream: [Card 16](../card-16/README.md) (Bias–Variance Trade-Off), [Card 17](../card-17/README.md) (Tuning $\alpha$ with CV) |

## Front Prompt
Why do unpruned decision trees overfit, and how do pre-pruning and post-pruning (cost-complexity) prevent it?

## Core Card Content
**Why it works:** Grown to full depth, a tree can isolate every single training point (including mislabeled outliers) into its own leaf — achieving 0% training error (very low bias) but terrible test generalization (very high variance).

$$\text{Cost-Complexity Pruning (CART): } R_\alpha(T) = R(T) + \alpha \cdot |T| \qquad (|T| = \text{number of leaf nodes, } \alpha \ge 0)$$

- **Pre-pruning (early stopping):** Halt splitting during growth via `max_depth`, `min_samples_split`, `min_samples_leaf`, or minimum impurity decrease. Fast, but risks stopping early before a useful interaction split (**"horizon effect"**).
- **Post-pruning:** Grow the full tree first, then prune subtrees bottom-up if removing them reduces validation error or minimizes $R_\alpha(T)$. Larger $\alpha$ produces smaller, higher-bias / lower-variance trees.
- **Geometric limitation:** Because splits are axis-aligned, approximating a diagonal boundary like $x_1 + x_2 > 1$ requires a deep staircase of many splits.

> **Exam Trap:** Increasing tree depth always decreases (or keeps equal) training error, decreases bias, and increases variance. A single decision tree is a **high-variance, unstable learner** (small data changes can flip the root split).

## Deeper Explanation
- **Exact meaning of $\alpha$ in $R_\alpha(T) = R(T) + \alpha |T|$:** Think of $\alpha$ as the **price per leaf node**.
  - When $\alpha = 0$, leaves are free, so the full unpruned tree wins ($R_0(T) = R(T)$ is minimized).
  - As $\alpha \to \infty$, leaves become infinitely expensive, so the tree collapses to a **single root leaf** ($|T| = 1$, predicting the majority class / global mean).
  - For an internal node $t$ covering subtree $T_t$ (with $|T_t| > 1$ leaves), collapsing $T_t$ to the single leaf $\{t\}$ is preferred when:
    $$R(t) + \alpha \le R(T_t) + \alpha |T_t| \iff \alpha \ge \frac{R(t) - R(T_t)}{|T_t| - 1}$$
    That ratio is the **effective $\alpha$** (weakest-link penalty) of node $t$!
- **Why the horizon effect hurts pre-pruning:** On an XOR-like dataset, splitting on $x_1$ alone produces $50/50$ children ($\mathrm{IG} = 0$) and splitting on $x_2$ alone produces $50/50$ children ($\mathrm{IG} = 0$). A pre-pruning rule requiring $\mathrm{IG} > 0$ halts at the root—missing the perfect 2-level tree!
- **How $\alpha$ is selected:** Never choose $\alpha$ on the training set (that always picks $\alpha = 0$!). Always tune $\alpha$ using a validation set or $k$-fold cross-validation.
- **Note on depth vs. instability:** Changing even 1–2 training rows can change which feature wins the root split, cascading into a completely different tree structure downstream.

## Simple Worked Example
A full tree $T$ has $|T| = 4$ leaves and training error $R(T) = 0.10$. A pruned subtree $T'$ collapses two branches to leave $|T'| = 2$ leaves with training error $R(T') = 0.16$. Compare $R_\alpha(T) = R(T) + \alpha |T|$:
1. **At $\alpha = 0.02$:**
   - $R_{0.02}(T) = 0.10 + 0.02(4) = \mathbf{0.18}$
   - $R_{0.02}(T') = 0.16 + 0.02(2) = 0.20$
   $\implies$ Keep the larger tree **$T$** ($0.18 < 0.20$).
2. **At $\alpha = 0.05$:**
   - $R_{0.05}(T) = 0.10 + 0.05(4) = 0.30$
   - $R_{0.05}(T') = 0.16 + 0.05(2) = \mathbf{0.26}$
   $\implies$ Prune to **$T'$** ($0.26 < 0.30$).
3. **Critical crossover $\alpha^*$:** $\alpha^* = \frac{R(T') - R(T)}{|T| - |T'|} = \frac{0.16 - 0.10}{4 - 2} = \frac{0.06}{2} = \mathbf{0.03}$.

## Practice & Cross-Links
- **Checkpoints:** *(Review [Q9](../checkpoints/README.md#checkpoint-q9) and [Q10](../checkpoints/README.md#checkpoint-q10))*
- **Related PYQs:** [Q37](../../../Pyqs/ml/q37/README.md), [Q34](../../../Pyqs/ml/q34/README.md), [Q35](../../../Pyqs/ml/q35/README.md)
- **Navigation:** [← Previous](../card-14/README.md) • [All ML Cards](../README.md) • [Next →](../card-16/README.md)
