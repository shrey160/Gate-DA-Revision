# Q33: Support Vector Machines — Soft-Margin $C$ & Kernels (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q33` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 11 — Soft-Margin SVM, Slack Variables & Hinge Loss](../../../Flashcards/ml/card-11/README.md), [Card 12 — SVM Dual Formulation, KKT Conditions & Kernel Trick](../../../Flashcards/ml/card-12/README.md) |

## Question

Use objective $\frac{1}{2} \|w\|^2 + C \sum_i \xi_i$ with $C > 0$. Which statements are correct?

- **A.** Larger $C$ penalizes slack more heavily relative to the norm term.
- **B.** Every symmetric function is a valid kernel.
- **C.** A kernel can produce a nonlinear boundary in the original feature space.
- **D.** SVM decision scores are automatically calibrated class probabilities.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

- **A (true):** In $\frac{1}{2}\|w\|^2 + C \sum_i \xi_i$, larger $C$ places more weight on margin violations ($\xi_i$), forcing a narrower margin that fits the training data more strictly (lower bias, higher variance; approaching hard-margin SVM as $C \to \infty$).
- **B (false):** By **Mercer's theorem**, a valid kernel $K(x, x')$ must be both **symmetric** AND **positive semidefinite (PSD)** (its Gram matrix $K$ must have all eigenvalues $\ge 0$ for every finite dataset). Symmetry alone is insufficient.
- **C (true):** A nonlinear kernel (e.g., polynomial or RBF/Gaussian) implicitly maps inputs into a higher-dimensional feature space $\phi(x)$ where the boundary is linear, which projects back to a **nonlinear** decision boundary in the original input space.
- **D (false):** Raw SVM scores $f(x) = w^T x + b$ are signed distances/margins—uncalibrated real numbers, not probabilities in $[0, 1]$. (Post-hoc calibration such as Platt scaling is required to obtain probabilities.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Large $C$ = **less** regularization (narrower margin, higher variance); valid kernels require **both** symmetry and positive semidefiniteness (Mercer's condition).
- **Concept Card:** [Card 11](../../../Flashcards/ml/card-11/README.md), [Card 12](../../../Flashcards/ml/card-12/README.md)
- **Navigation:** [← Previous](../q32/README.md) • [All ML PYQs](../README.md) • [Next →](../q34/README.md)
