# Card 14: Gain Ratio, Continuous Features & Regression Trees

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M5 — Decision Trees, Impurity Criteria & Pruning |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | [Checkpoint Q10](../checkpoints/README.md#checkpoint-q10) |
| **Cross-Subject Bridges** | Upstream: [DBMS — Card 14](../../dbms-warehousing/card-14/README.md) (Tree-based partitioning) • Next: [Card 15](../card-15/README.md) (Overfitting & Pruning) |

## Front Prompt
Why is raw Information Gain biased toward high-cardinality features, and how do Regression Trees split?

## Core Card Content
**Why it works:** A unique ID column (like Roll Number) splits data into 1-sample pure leaves, achieving maximum Information Gain while generalizing terribly! **Gain Ratio (C4.5)** normalizes IG by the intrinsic spread of the split itself (`SplitInfo`).

$$\operatorname{GainRatio}(S, A) = \frac{\mathrm{IG}(S, A)}{\operatorname{SplitInfo}(S, A)}, \qquad \text{where } \operatorname{SplitInfo} = -\sum_v \frac{|S_v|}{|S|} \log_2\!\left(\frac{|S_v|}{|S|}\right)$$

$$\text{Regression Tree split: minimize weighted MSE (variance): } \frac{|S_L|}{|S|}\operatorname{Var}(S_L) + \frac{|S_R|}{|S|}\operatorname{Var}(S_R)$$

- **Continuous features:** Sort unique values and test candidate midpoints $\frac{x_{(i)} + x_{(i+1)}}{2}$ (for classification, only midpoints where the class label changes can be optimal).
- **Regression Tree predictions:** Each leaf predicts the **mean** of its training targets (minimizing MSE) or **median** (if minimizing MAE), producing a piecewise-constant step function.
- **Invariance:** Trees are invariant to monotonic transformations (scaling, log) of individual features — no standardization needed!

> **Exam Trap:** Regression trees **cannot extrapolate** outside the range of training target values $[\min y_{\text{train}}, \max y_{\text{train}}]$ because every leaf outputs a training-set average.

## Deeper Explanation
- **Gain Ratio pitfall (very small `SplitInfo`):** If a feature creates one huge branch (99%) and one tiny branch (1%), $\operatorname{SplitInfo}$ is tiny, which can artificially inflate Gain Ratio. In practice, C4.5 considers only attributes whose $\mathrm{IG}$ is at least the average $\mathrm{IG}$ among candidates before ranking by Gain Ratio.
- **Maximizing variance reduction = minimizing weighted SSE:** Note that for any node,
  $$|S|\operatorname{Var}(S) = |S_L|\operatorname{Var}(S_L) + |S_R|\operatorname{Var}(S_R) + \frac{|S_L||S_R|}{|S|}(\bar{y}_L - \bar{y}_R)^2$$
  So minimizing weighted child variance is equivalent to maximizing the between-child mean separation! Note also that whether you divide variance by $n$ or compute raw RSS $\sum (y_i - \bar{y})^2$, the optimal split is identical.
- **Mean vs. Median leaf constant:**
  - Under **MSE / RSS** $\sum (y_i - c)^2$: setting derivative $-2\sum(y_i - c) = 0$ yields $c^* = \bar{y}$ (arithmetic **mean**).
  - Under **MAE / SAE** $\sum |y_i - c|$: optimality requires equal counts left and right, yielding $c^* = \operatorname{median}(y)$.
- **Why greedy splitting is not globally optimal:** CART/ID3/C4.5 pick the best split at *this* node without lookahead. A globally optimal shallow tree (e.g., XOR-like pairs) can be missed by greedy myopic selection.

## Simple Worked Example
1. **Gain Ratio resisting a unique ID column:** Dataset has $n = 4$ balanced samples (2 Pos, 2 Neg), so parent entropy $H(S) = 1.0$ bit.
   - **Feature `RollNo`** (4 distinct values, 1 sample each): every leaf is pure $\implies \mathrm{IG} = 1.0 - 0 = 1.0$. But $\operatorname{SplitInfo} = -4(\frac{1}{4}\log_2 \frac{1}{4}) = 2.0$, so $\operatorname{GainRatio} = \frac{1.0}{2.0} = \mathbf{0.50}$.
   - **Feature `RealFeat`** (2 balanced branches, both pure): $\mathrm{IG} = 1.0$, $\operatorname{SplitInfo} = -2(\frac{1}{2}\log_2 \frac{1}{2}) = 1.0$, so $\operatorname{GainRatio} = \frac{1.0}{1.0} = \mathbf{1.00}$ (correctly wins!).
2. **Regression leaf prediction:** Leaf has targets $y = [1, 2, 6]$.
   - Mean $c = \frac{1 + 2 + 6}{3} = \mathbf{3}$ minimizes RSS: $(1-3)^2 + (2-3)^2 + (6-3)^2 = 4 + 1 + 9 = 14$ (vs. median $2$: $1 + 0 + 16 = 17$).
   - Median $c = \mathbf{2}$ minimizes SAE: $|1-2| + |2-2| + |6-2| = 1 + 0 + 4 = 5$ (vs. mean $3$: $2 + 1 + 3 = 6$).

## Practice & Cross-Links
- **Checkpoints:** [Q10](../checkpoints/README.md#checkpoint-q10)
- **Related PYQs:** [Q36](../../../Pyqs/ml/q36/README.md), [Q37](../../../Pyqs/ml/q37/README.md)
- **Navigation:** [← Previous](../card-13/README.md) • [All ML Cards](../README.md) • [Next →](../card-15/README.md)
