# Card 24: Master Model Comparison (GATE DA Quick-Recall)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M8 — Unsupervised Learning: k-Means, k-Medoids, Hierarchical & PCA |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 17 |
| **Related Checkpoint(s)** | — *(Synthesizes [Q1–Q16](../checkpoints/README.md))* |
| **Cross-Subject Bridges** | Upstream: [DBMS — Card 16](../../dbms-warehousing/card-16/README.md) (Scaling summary) • Downstream: [AI Deck](../../ai/README.md) (Stage 6 synthesis) |

## Front Prompt
Summarize the key properties (generative vs discriminative, linear vs nonlinear, scaling sensitivity) of every GATE DA ML model.

## Core Card Content

| Model | Type / Paradigm | Decision Boundary | Needs Scaling? | Key Hyperparameter |
| :--- | :--- | :--- | :---: | :--- |
| **Ridge Reg.** | Supervised (Reg.) | Linear | **Yes** | $\lambda$ (L2 penalty) |
| **Logistic Reg.** | Discriminative | Linear | **Yes** (with reg.) | $\lambda$ or $C$ |
| **Naive Bayes** | Generative | Linear (shared var) / Quad | **No** | Laplace $\alpha$ |
| **LDA** | Generative | Linear (shared $\Sigma$) | **No** | Components $\le C - 1$ |
| **k-NN** | Non-parametric / Lazy | Nonlinear (Voronoi) | **Yes** | $k$, distance metric |
| **SVM** | Discriminative (Margin) | Linear / Kernel Nonlinear | **Yes** | $C$, kernel $\gamma / p$ |
| **Decision Tree** | Non-parametric | Axis-aligned nonlinear | **No** | Depth, `min_samples`, $\alpha$ |
| **MLP** | Discriminative (NN) | Universal nonlinear | **Yes** | Layers, units, $\eta$ |
| **k-Means / PCA** | Unsupervised | Convex Voronoi / Linear | **Yes** | Clusters $k$ / PCs $k$ |

> **Exam Trap:** Tree models (Decision Trees) and Naive Bayes are unaffected by monotonic feature scaling; distance-, dot-product-, gradient-, and variance-based models (k-NN, SVM, Ridge, MLP, k-Means, PCA) **require scaling**.

## Deeper Explanation
- **Generative vs. Discriminative (fast exam test):**
  - **Generative** models learn the joint $P(x, y) = P(x \mid y) P(y)$ and invert via Bayes' rule (**Naive Bayes**, **LDA**). They handle missing features naturally and shine on small datasets when distributional assumptions hold.
  - **Discriminative** models learn $P(y \mid x)$ or a decision boundary $f(x)$ directly without modeling $P(x)$ (**Logistic Regression**, **SVM**, **MLP**, **Decision Tree**, **k-NN**). They typically achieve lower asymptotic error when assumptions are violated.
- **Parametric vs. Non-parametric:**
  - **Parametric** (fixed parameter count independent of $n$): OLS, Ridge, Logistic, Naive Bayes, LDA, Linear SVM, fixed-architecture MLP.
  - **Non-parametric** (effective complexity grows with $n$): k-NN, RBF-kernel SVM, unpruned Decision Trees.
- **Why LDA doesn't need scaling:** Linear rescaling of a feature ($x' = ax$) multiplies the corresponding rows/columns of $\Sigma$ and $\mu_k$ identically, canceling out inside $x^T \Sigma^{-1} \mu_k$! *(Exception: if you mix LDA with regularization or inspect raw weights directly, standardizing helps interpretation.)*
- **Convexity quick-recall:**
  - **Guaranteed global optimum:** OLS, Ridge, Logistic Regression (BCE), Linear/Kernel SVM, PCA (top-$k$ eigenproblem).
  - **Local optimum / greedy only:** MLP, $k$-Means, $k$-Medoids, greedy Decision Trees, Hierarchical Clustering.

## Simple Worked Example
Quick exam-triage drill — pick **needs scaling?** and **convex global optimum?** for 4 GATE scenarios:
1. **Unregularized Decision Tree on `{Salary (₹), Age (yrs)}`** $\to$ Scaling: **No** (threshold ordering unchanged by monotonic scaling). Convex global optimum: **No** (top-down greedy).
2. **RBF-kernel SVM on `{Income ($), Credit Score}`** $\to$ Scaling: **Yes** (otherwise Income dominates $\|x - z\|_2^2$). Convex global optimum: **Yes** (dual QP is concave maximization).
3. **Ridge Regression on correlated tabular features with $d > n$** $\to$ Scaling: **Yes** (otherwise large-scale features are unfairly under-penalized; leave intercept $w_0$ unpenalized). Convex global optimum: **Yes** ($X^TX + \lambda I \succ 0$).
4. **Gaussian LDA on 3 classes in $\mathbb{R}^{10}$** $\to$ Scaling: **No** (shared $\Sigma^{-1}$ cancels linear rescaling). Max projection dimensions: $\min(10, 3 - 1) = \mathbf{2}$.

## Practice & Cross-Links
- **Checkpoints:** *(Review all [Q1–Q16](../checkpoints/README.md))*
- **Related PYQs:** [Q01](../../../Pyqs/ml/q01/README.md), [Q04](../../../Pyqs/ml/q04/README.md), [Q22](../../../Pyqs/ml/q22/README.md), [Q37](../../../Pyqs/ml/q37/README.md), [Q60](../../../Pyqs/ml/q60/README.md)
- **Navigation:** [← Previous](../card-23/README.md) • [All ML Cards](../README.md)
