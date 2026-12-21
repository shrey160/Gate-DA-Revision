# Card 13: Impurity Measures: Entropy, Gini Index & Information Gain

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M5 — Decision Trees, Impurity Criteria & Pruning |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | [Checkpoint Q9](../checkpoints/README.md#checkpoint-q9) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 03](../../maths/card-03/README.md) (Discrete Probabilities), [Python/DSA — Card 11](../../python-dsa/card-11/README.md) (Tree Structures) • Downstream: [Card 14](../card-14/README.md) (Gain Ratio), [Card 15](../card-15/README.md) (Pruning) |

## Front Prompt
How does a classification tree choose the best split at each node, and how do Entropy, Gini, and Misclassification Error compare?

## Core Card Content
**Why it works:** Decision trees recursively partition feature space with axis-aligned splits ($x_j \le t$) to make child nodes as "pure" (single-class) as possible. At each node, the tree greedily picks the feature and threshold that maximize the drop in weighted impurity.

$$\text{Entropy: } H(S) = -\sum p_k \log_2 p_k \quad \Big| \quad \text{Gini: } G(S) = 1 - \sum p_k^2 \quad \Big| \quad \text{Error: } E(S) = 1 - \max_k p_k$$

$$\text{Information Gain: } \mathrm{IG}(S, A) = H(S) - \sum_v \frac{|S_v|}{|S|} H(S_v)$$

- **Range for $K$ classes:** All three equal $0$ for a pure node. At uniform split ($p_k = 1/K$): max Entropy $= \log_2 K$ ($1.0$ for binary), max Gini $= 1 - 1/K$ ($0.5$ for binary), max Error $= 1 - 1/K$ ($0.5$ for binary).
- **Why not split using Misclassification Error?** Error is piecewise linear (**not strictly concave**), so a split that improves class purity (e.g., $80/20 \to 100/0$ and $60/40$) can yield **zero** Error Gain, whereas strictly concave Entropy and Gini strictly reward purer children!

> **Exam Trap:** Entropy uses **log base 2** (bits) in ID3/C4.5. Gini avoids logarithms, making CART slightly faster, and both usually pick very similar splits.

## Deeper Explanation
- **Jensen's inequality geometry:** For any binary node with positive proportion $p \in [0, 1]$, plot $H(p)$, $G(p) = 2p(1 - p)$, and $E(p) = \min(p, 1 - p)$.
  - A weighted average of child impurities lies on the **chord** connecting $(p_L, I(p_L))$ and $(p_R, I(p_R))$, directly above $p_{\text{parent}}$!
  - Because **Entropy** and **Gini** are **strictly concave**, every non-trivial split ($p_L \neq p_R$) puts the chord strictly *below* the parent curve $\implies$ impurity drop is **strictly positive**.
  - Because **Misclassification Error** is linear on $[0, 0.5]$ and linear on $[0.5, 1]$, whenever both children stay on the *same side* of $0.5$, the chord lies **right on the curve** $\implies$ zero gain!
- **Convention for $0 \log_2 0$:** By continuity ($\lim_{p \to 0^+} p \log_2 p = 0$), always take $0 \log_2 0 = 0$.
- **Relation between Gini and expected error:** Gini $G(S) = \sum_{k=1}^K p_k(1 - p_k)$ is the expected misclassification rate if you assign each sample a random class drawn from the node's own distribution $(p_1, \ldots, p_K)$.

## Simple Worked Example
**Why Misclassification Error fails while Entropy & Gini succeed ($80/20 \to 100/0 + 60/40$):**

Suppose a parent node has **100 samples**: **80 Pos, 20 Neg** ($p = 0.8$). A candidate split creates two equal 50-sample children:
- **Left child (50 samples):** 50 Pos, 0 Neg ($100/0$, completely pure!)
- **Right child (50 samples):** 30 Pos, 20 Neg ($60/40$)
*(Check totals: $50 + 30 = 80$ Pos, $0 + 20 = 20$ Neg, $50 + 50 = 100$ total.)*

| Criterion | Parent ($80/20$) | Left ($100/0$) | Right ($60/40$) | Weighted Child | Gain (Parent − Child) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Misclassification Error** $E$ | $1 - 0.8 = 0.200$ | $1 - 1.0 = 0.000$ | $1 - 0.6 = 0.400$ | $0.5(0) + 0.5(0.4) = 0.200$ | **$0.000$** (blind!) |
| **Gini Index** $G$ | $1 - (0.8^2 + 0.2^2) = 0.320$ | $0.000$ | $1 - (0.6^2 + 0.4^2) = 0.480$ | $0.5(0) + 0.5(0.48) = 0.240$ | **$+0.080 > 0$** |
| **Entropy** $H$ (bits) | $-0.8\log_2 0.8 - 0.2\log_2 0.2 \approx 0.722$ | $0.000$ | $-0.6\log_2 0.6 - 0.4\log_2 0.4 \approx 0.971$ | $0.5(0) + 0.5(0.971) \approx 0.485$ | **$+0.236 > 0$** |

Misclassification Error sees **zero improvement** because both children still have the same majority class (`Pos`, since $1.0 > 0.5$ and $0.6 > 0.5$). Entropy and Gini strictly reward producing a pure `100/0` leaf!

## Practice & Cross-Links
- **Checkpoints:** [Q9](../checkpoints/README.md#checkpoint-q9)
- **Related PYQs:** [Q34](../../../Pyqs/ml/q34/README.md), [Q35](../../../Pyqs/ml/q35/README.md)
- **Navigation:** [← Previous](../card-12/README.md) • [All ML Cards](../README.md) • [Next →](../card-14/README.md)
