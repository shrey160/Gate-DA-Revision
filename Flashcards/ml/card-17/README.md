# Card 17: Cross-Validation: k-Fold, Stratified & LOOCV

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M6 — Bias–Variance Trade-Off & Cross-Validation (k-Fold, LOOCV) |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 12 |
| **Related Checkpoint(s)** | [Checkpoint Q12](../checkpoints/README.md#checkpoint-q12) |
| **Cross-Subject Bridges** | Upstream: [Card 02](../card-02/README.md) (Hat matrix $H$ for LOOCV shortcut), [DBMS — Card 16](../../dbms-warehousing/card-16/README.md) (Scaling must stay inside folds!) |

## Front Prompt
Compare Holdout, $k$-Fold CV, and Leave-One-Out CV (LOOCV) on bias, variance, and compute cost, and state the Data Leakage rule.

## Core Card Content
**Why it works:** A single train/validation split wastes data and makes error estimates noisy depending on which points landed in validation. $k$-Fold CV partitions the data into $k$ equal folds, trains $k$ times (each fold serves once as validation), and averages the $k$ validation scores.

$$\mathrm{CV}_{(k)} = \frac{1}{k}\sum_{j=1}^k \mathrm{Err}_j \qquad \Big| \qquad \text{LOOCV } (k = n): \text{trains } n \text{ models on } n - 1 \text{ points each}$$

- **$k$-Fold (typical $k = 5$ or $10$):** Best bias–variance compromise for estimating test error. Use **Stratified $k$-Fold** on imbalanced classification so every fold preserves class proportions.
- **LOOCV ($k = n$):** Nearly unbiased estimate of test error (trains on almost all $n - 1$ points) and deterministic (no random split), but has **high variance** (the $n$ training sets overlap by $n - 2$ points, so their errors are strongly positively correlated) and high compute cost.
- **OLS LOOCV shortcut:** For linear regression, LOOCV needs only **one fit**:
  $$\mathrm{LOOCV} = \frac{1}{n}\sum_{i=1}^n \left(\frac{y_i - \hat{y}_i}{1 - h_{ii}}\right)^2$$
  where $h_{ii}$ is the leverage (diagonal of hat matrix $H$).

> **Exam Trap (Data Leakage):** Preprocessing steps like standardization (mean/SD), imputation, feature selection, or PCA **must be fit only on the training fold inside each CV iteration** — never on the full dataset before splitting!

## Deeper Explanation
- **Bias–Variance–Compute comparison table:**

| Method | Training Set Size per Fit | Bias of Error Estimate | Variance of Error Estimate | Compute Cost |
| :--- | :---: | :---: | :---: | :---: |
| **Holdout** (e.g., 70/30) | Smallest ($0.7n$) | Highest (pessimistic) | High (depends on 1 split) | Lowest (1 fit) |
| **$k$-Fold CV** ($k = 5, 10$) | $\frac{k - 1}{k} n$ | Low–Moderate | Lower (balanced) | Moderate ($k$ fits) |
| **LOOCV** ($k = n$) | Largest ($n - 1$) | Lowest (nearly unbiased) | **High** (correlated folds!) | Highest ($n$ fits, except OLS) |

- **Unequal fold sizes trap:** The unweighted formula $\frac{1}{k}\sum \mathrm{Err}_j$ is exact when folds have *equal* sizes. If fold sizes $n_1, n_2$ differ, the pooled per-observation metric must be **size-weighted**: $\frac{n_1 \mathrm{MSE}_1 + n_2 \mathrm{MSE}_2}{n_1 + n_2}$!
- **Structured data leakage:**
  - **Entity/Patient leakage:** Multiple rows from the same person must stay together in the *same* fold (`GroupKFold`).
  - **Temporal leakage:** For forecasting future values, always train on past and validate on future (never randomly shuffle future rows into training!).
  - **Unsupervised leakage:** Even PCA and z-score scaling leak distribution info if fit on all $n$ rows before CV—ignoring labels does *not* make them leak-free!
- **Note on the OLS leverage shortcut:** High-leverage points ($h_{ii}$ close to $1$) explode $(1 - h_{ii})^{-2}$, showing mathematically why points that strongly pull the regression line cause big leave-one-out errors.

## Simple Worked Example
Intercept-only OLS on $y = (2, 0, 1)$ gives $\hat{y}_i = \bar{y} = 1$, residuals $e = (1, -1, 0)$, and hat diagonal $h_{ii} = \frac{1}{3}$ for all $i$:
1. **Training MSE:** $\frac{1^2 + (-1)^2 + 0^2}{3} = \frac{2}{3} \approx 0.667$.
2. **LOOCV adjusted residuals $e_i^{\text{LOO}} = \frac{e_i}{1 - h_{ii}}$:**
   - $e_1^{\text{LOO}} = \frac{1}{1 - 1/3} = \mathbf{1.5}$ *(verify: leave out $2 \to$ mean of $\{0, 1\} = 0.5 \to 2 - 0.5 = 1.5$)*
   - $e_2^{\text{LOO}} = \frac{-1}{2/3} = \mathbf{-1.5}$ *(verify: leave out $0 \to$ mean of $\{2, 1\} = 1.5 \to 0 - 1.5 = -1.5$)*
   - $e_3^{\text{LOO}} = \frac{0}{2/3} = \mathbf{0}$ *(verify: leave out $1 \to$ mean of $\{2, 0\} = 1 \to 1 - 1 = 0$)*
3. **LOOCV MSE:** $\frac{1.5^2 + (-1.5)^2 + 0^2}{3} = \frac{2.25 + 2.25 + 0}{3} = \mathbf{1.5}$ (computed in **1 fit** instead of 3!).

## Practice & Cross-Links
- **Checkpoints:** [Q12](../checkpoints/README.md#checkpoint-q12)
- **Related PYQs:** [Q41](../../../Pyqs/ml/q41/README.md), [Q42](../../../Pyqs/ml/q42/README.md), [Q43](../../../Pyqs/ml/q43/README.md), [Q44](../../../Pyqs/ml/q44/README.md)
- **Navigation:** [← Previous](../card-16/README.md) • [All ML Cards](../README.md) • [Next →](../card-18/README.md)
