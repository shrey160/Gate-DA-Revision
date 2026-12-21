# Machine Learning (`ml`) — 60 Q&A Revision Bank

> **GATE 2027 • Data Science & AI (DA) • Section 6 Revision Bank**
>
> All 60 GATE-style practice questions covering regression, ridge, logistic regression, kNN, Naive Bayes, LDA, SVM, decision trees, bias–variance, CV, neural networks, clustering, and PCA—each with its worked explanation directly below.
>
> **60 Worked Q&A Cards** • **MCQ / MSQ / NAT** • **Cover-&-Reveal Layout**

---

## How to Use This Bank

Cover the collapsed **Reveal Answer & Worked Solution** strip beneath each question while solving, then reveal immediately. Pay close attention to stated loss scaling (summed vs. averaged), covariance denominators ($n - 1$), and exact margin definitions (one-sided vs. full width).

---

## High-Yield ML Formulas & Classic Exam Traps

- **OLS & Ridge:** Hat matrix $H = Z(Z^T Z)^{-1} Z^T$ is symmetric & idempotent. Test $R^2 = 1 - \text{RSS}/\text{TSS}$ can be negative. Averaging loss by $1/n$ multiplies the effective ridge penalty by $n$.
- **Classifiers & Margins:** Logistic $\frac{\partial L}{\partial w} = (p - y)x$; Bayes cost threshold $p \ge \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}}$. Full SVM margin $= \frac{2}{\|w\|}$ (one-sided $= \frac{1}{\|w\|}$); hinge loss $= \max(0, 1 - y \cdot f(x))$.
- **Trees, Bias–Variance & CV:** $\text{Gini} = 1 - \sum p_k^2$. $\mathbb{E}[(y - \hat{f})^2] = \text{Bias}^2 + \text{Var} + \sigma^2$. OLS LOOCV shortcut: $\frac{e_i}{1 - h_{ii}}$. Fit scalers & PCA strictly inside each training fold.
- **Clustering & PCA:** k-Means minimizes SSE (mean); k-Medoids minimizes $L_1$ (observed point). Sample PCA eigenvalues: $\lambda_k = \frac{\sigma_k^2}{n - 1}$; centered data has at most $\min(n - 1, p)$ positive components.

*Source: Compiled from `GATE_DA_ML_Revision_Bank.pdf` (originally `Machine_Learning_QnA.pdf`, 60 original GATE-style practice questions), aligned to the official IIT Madras GATE 2027 DA Syllabus (Section 6).*

---

## Parts Overview (I–V)

| Part | Topic Coverage (GATE DA Section 6) | Card IDs | Questions |
| :--- | :--- | :---: | :---: |
| **Part I** | Tasks & Metrics, Simple & Multiple OLS, Hat Matrix, Ridge Regression | `Q01` – `Q15` | 15 Qs |
| **Part II** | Logistic Regression, kNN, Naive Bayes, Gaussian LDA & SVM | `Q16` – `Q33` | 18 Qs |
| **Part III** | Decision Trees (Gini/RSS), Bias–Variance Decomposition & Cross-Validation | `Q34` – `Q44` | 11 Qs |
| **Part IV** | Feed-Forward MLPs, ReLU, Softmax & Backpropagation | `Q45` – `Q49` | 5 Qs |
| **Part V** | k-Means, k-Medoids, Hierarchical Linkage & PCA / SVD | `Q50` – `Q60` | 11 Qs |

---

## Complete Question Index (Q01–Q60)

### Part I — Evaluation, Linear Regression & Ridge Regularization (Q01–Q15)

| ID | Topic | Type | Page | Matching Flashcard(s) |
| :---: | :--- | :---: | :---: | :--- |
| [Q01](./q01/README.md) | Tasks & Evaluation (Discrete Label Encoding) | MCQ | 2 | [Card 06](../../Flashcards/ml/card-06/README.md) |
| [Q02](./q02/README.md) | Tasks & Evaluation (MSE Calculation) | NAT | 2 | [Card 06](../../Flashcards/ml/card-06/README.md) |
| [Q03](./q03/README.md) | Tasks & Evaluation (F1 Score) | NAT | 2 | [Card 06](../../Flashcards/ml/card-06/README.md) |
| [Q04](./q04/README.md) | Tasks & Evaluation (Parameters vs. Hyperparameters & Test Leakage) | MSQ | 2 | [Card 03](../../Flashcards/ml/card-03/README.md), [Card 17](../../Flashcards/ml/card-17/README.md) |
| [Q05](./q05/README.md) | Simple Regression (OLS Slope) | NAT | 2 | [Card 01](../../Flashcards/ml/card-01/README.md) |
| [Q06](./q06/README.md) | Simple Regression (RSS Calculation) | NAT | 2 | [Card 01](../../Flashcards/ml/card-01/README.md) |
| [Q07](./q07/README.md) | Simple Regression (OLS Training Properties) | MSQ | 3 | [Card 01](../../Flashcards/ml/card-01/README.md) |
| [Q08](./q08/README.md) | Simple Regression (Test $R^2$ Range) | MCQ | 3 | [Card 06](../../Flashcards/ml/card-06/README.md), [Card 01](../../Flashcards/ml/card-01/README.md) |
| [Q09](./q09/README.md) | Multiple Regression (Normal Equations, No Intercept) | NAT | 3 | [Card 02](../../Flashcards/ml/card-02/README.md) |
| [Q10](./q10/README.md) | Multiple Regression (Rank Deficiency & Projection) | MSQ | 3 | [Card 02](../../Flashcards/ml/card-02/README.md) |
| [Q11](./q11/README.md) | Multiple Regression (Hat Matrix Properties) | MCQ | 3 | [Card 02](../../Flashcards/ml/card-02/README.md) |
| [Q12](./q12/README.md) | Ridge Regression (Summed Loss) | NAT | 4 | [Card 03](../../Flashcards/ml/card-03/README.md) |
| [Q13](./q13/README.md) | Ridge Regression (Averaged Loss Scaling) | NAT | 4 | [Card 03](../../Flashcards/ml/card-03/README.md) |
| [Q14](./q14/README.md) | Ridge Regression (Uniqueness, Monotonicity & Scaling) | MSQ | 4 | [Card 03](../../Flashcards/ml/card-03/README.md) |
| [Q15](./q15/README.md) | Ridge Regression (Limit as $\lambda \to \infty$) | MCQ | 4 | [Card 03](../../Flashcards/ml/card-03/README.md) |

### Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM (Q16–Q33)

| ID | Topic | Type | Page | Matching Flashcard(s) |
| :---: | :--- | :---: | :---: | :--- |
| [Q16](./q16/README.md) | Logistic Regression (Log-Odds to Probability) | NAT | 4 | [Card 04](../../Flashcards/ml/card-04/README.md) |
| [Q17](./q17/README.md) | Logistic Regression (Binary Cross-Entropy Gradient) | NAT | 4 | [Card 05](../../Flashcards/ml/card-05/README.md) |
| [Q18](./q18/README.md) | Logistic Regression (Bayes Cost-Sensitive Threshold) | MCQ | 5 | [Card 04](../../Flashcards/ml/card-04/README.md), [Card 06](../../Flashcards/ml/card-06/README.md) |
| [Q19](./q19/README.md) | Logistic Regression (Boundary, Odds Ratio & Separation) | MSQ | 5 | [Card 04](../../Flashcards/ml/card-04/README.md), [Card 05](../../Flashcards/ml/card-05/README.md) |
| [Q20](./q20/README.md) | k-Nearest Neighbors (Uniform 3NN Classification) | MCQ | 5 | [Card 07](../../Flashcards/ml/card-07/README.md) |
| [Q21](./q21/README.md) | k-Nearest Neighbors (Uniform 3NN Regression) | NAT | 5 | [Card 07](../../Flashcards/ml/card-07/README.md) |
| [Q22](./q22/README.md) | k-Nearest Neighbors (Scaling, Ties & $K = n$) | MSQ | 5 | [Card 07](../../Flashcards/ml/card-07/README.md) |
| [Q23](./q23/README.md) | Naive Bayes (Binary Posterior Calculation) | NAT | 5 | [Card 08](../../Flashcards/ml/card-08/README.md) |
| [Q24](./q24/README.md) | Naive Bayes (Laplace Smoothing) | NAT | 6 | [Card 08](../../Flashcards/ml/card-08/README.md) |
| [Q25](./q25/README.md) | Naive Bayes (Conditional Independence & Log Scores) | MSQ | 6 | [Card 08](../../Flashcards/ml/card-08/README.md) |
| [Q26](./q26/README.md) | Naive Bayes (Bernoulli Absent Features) | MCQ | 6 | [Card 08](../../Flashcards/ml/card-08/README.md) |
| [Q27](./q27/README.md) | Linear Discriminant Analysis (Equal-Prior 1D Boundary) | NAT | 6 | [Card 09](../../Flashcards/ml/card-09/README.md) |
| [Q28](./q28/README.md) | Linear Discriminant Analysis (Unequal-Prior 1D Boundary) | NAT | 6 | [Card 09](../../Flashcards/ml/card-09/README.md) |
| [Q29](./q29/README.md) | Linear Discriminant Analysis (Shared Covariance Properties) | MSQ | 6 | [Card 09](../../Flashcards/ml/card-09/README.md) |
| [Q30](./q30/README.md) | Support Vector Machines (Full Geometric Margin) | NAT | 7 | [Card 10](../../Flashcards/ml/card-10/README.md) |
| [Q31](./q31/README.md) | Support Vector Machines (1D One-Sided Margin) | NAT | 7 | [Card 10](../../Flashcards/ml/card-10/README.md) |
| [Q32](./q32/README.md) | Support Vector Machines (Summed Hinge Loss) | NAT | 7 | [Card 11](../../Flashcards/ml/card-11/README.md) |
| [Q33](./q33/README.md) | Support Vector Machines (Soft-Margin $C$ & Kernels) | MSQ | 7 | [Card 11](../../Flashcards/ml/card-11/README.md), [Card 12](../../Flashcards/ml/card-12/README.md) |

### Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation (Q34–Q44)

| ID | Topic | Type | Page | Matching Flashcard(s) |
| :---: | :--- | :---: | :---: | :--- |
| [Q34](./q34/README.md) | Decision Trees (Symmetric Gini Decrease) | NAT | 7 | [Card 13](../../Flashcards/ml/card-13/README.md) |
| [Q35](./q35/README.md) | Decision Trees (Weighted Gini Decrease) | NAT | 7 | [Card 13](../../Flashcards/ml/card-13/README.md) |
| [Q36](./q36/README.md) | Decision Trees (Regression Leaf RSS Minimizer) | NAT | 7 | [Card 14](../../Flashcards/ml/card-14/README.md) |
| [Q37](./q37/README.md) | Decision Trees (Greedy Splits, Pruning & Scaling) | MSQ | 8 | [Card 14](../../Flashcards/ml/card-14/README.md), [Card 15](../../Flashcards/ml/card-15/README.md) |
| [Q38](./q38/README.md) | Bias & Variance (Expected MSE from Samples) | NAT | 8 | [Card 16](../../Flashcards/ml/card-16/README.md) |
| [Q39](./q39/README.md) | Bias & Variance (Additive Decomposition) | NAT | 8 | [Card 16](../../Flashcards/ml/card-16/README.md) |
| [Q40](./q40/README.md) | Bias & Variance (Squared-Error Decomposition Claim) | MCQ | 8 | [Card 16](../../Flashcards/ml/card-16/README.md) |
| [Q41](./q41/README.md) | Cross-Validation (k-Fold Training Size) | NAT | 8 | [Card 17](../../Flashcards/ml/card-17/README.md) |
| [Q42](./q42/README.md) | Cross-Validation (Pooled Unequal-Fold MSE) | NAT | 8 | [Card 17](../../Flashcards/ml/card-17/README.md) |
| [Q43](./q43/README.md) | Cross-Validation (OLS LOOCV Hat Shortcut) | NAT | 8 | [Card 17](../../Flashcards/ml/card-17/README.md) |
| [Q44](./q44/README.md) | Cross-Validation (Leakage & Dependence Prevention) | MSQ | 9 | [Card 17](../../Flashcards/ml/card-17/README.md) |

### Part IV — Feed-Forward Neural Networks, Softmax & Backpropagation (Q45–Q49)

| ID | Topic | Type | Page | Matching Flashcard(s) |
| :---: | :--- | :---: | :---: | :--- |
| [Q45](./q45/README.md) | Neural Networks (Parameter Count) | NAT | 9 | [Card 18](../../Flashcards/ml/card-18/README.md) |
| [Q46](./q46/README.md) | Neural Networks (ReLU Forward Pass) | NAT | 9 | [Card 18](../../Flashcards/ml/card-18/README.md), [Card 19](../../Flashcards/ml/card-19/README.md) |
| [Q47](./q47/README.md) | Neural Networks (Softmax Probability) | NAT | 9 | [Card 19](../../Flashcards/ml/card-19/README.md) |
| [Q48](./q48/README.md) | Neural Networks (Backpropagation Chain Rule) | NAT | 9 | [Card 20](../../Flashcards/ml/card-20/README.md) |
| [Q49](./q49/README.md) | Neural Networks (Affine Composition, GD & Softmax Shift) | MSQ | 9 | [Card 18](../../Flashcards/ml/card-18/README.md), [Card 19](../../Flashcards/ml/card-19/README.md), [Card 20](../../Flashcards/ml/card-20/README.md) |

### Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA (Q50–Q60)

| ID | Topic | Type | Page | Matching Flashcard(s) |
| :---: | :--- | :---: | :---: | :--- |
| [Q50](./q50/README.md) | k-Means & Medoids (One Lloyd Step SSE) | NAT | 10 | [Card 21](../../Flashcards/ml/card-21/README.md) |
| [Q51](./q51/README.md) | k-Means & Medoids (1D Medoid $L_1$ Cost) | NAT | 10 | [Card 21](../../Flashcards/ml/card-21/README.md) |
| [Q52](./q52/README.md) | k-Means & Medoids (Monotonicity, Nonconvexity & Scale) | MSQ | 10 | [Card 21](../../Flashcards/ml/card-21/README.md) |
| [Q53](./q53/README.md) | k-Means & Medoids (SSE Center Minimizer) | MCQ | 10 | [Card 21](../../Flashcards/ml/card-21/README.md) |
| [Q54](./q54/README.md) | Hierarchical Clustering (Complete Linkage) | NAT | 10 | [Card 22](../../Flashcards/ml/card-22/README.md) |
| [Q55](./q55/README.md) | Hierarchical Clustering (Average Linkage) | NAT | 10 | [Card 22](../../Flashcards/ml/card-22/README.md) |
| [Q56](./q56/README.md) | Hierarchical Clustering (Dendrograms, Chaining & Splits) | MSQ | 11 | [Card 22](../../Flashcards/ml/card-22/README.md) |
| [Q57](./q57/README.md) | Principal Component Analysis (Explained Variance Ratio) | NAT | 11 | [Card 23](../../Flashcards/ml/card-23/README.md) |
| [Q58](./q58/README.md) | Principal Component Analysis (Reconstruction Error) | NAT | 11 | [Card 23](../../Flashcards/ml/card-23/README.md) |
| [Q59](./q59/README.md) | Principal Component Analysis (SVD to Covariance Eigenvalue) | NAT | 11 | [Card 23](../../Flashcards/ml/card-23/README.md) |
| [Q60](./q60/README.md) | Principal Component Analysis (Sign Flip, Scaling & Rank) | MSQ | 11 | [Card 23](../../Flashcards/ml/card-23/README.md), [Card 24](../../Flashcards/ml/card-24/README.md) |

---

## Navigation

- **ML Flashcards Deck (24 Cards + 16 Checkpoints):** [Flashcards/ml/README.md](../../Flashcards/ml/README.md)
- **Original Source PDF:** [GATE_DA_ML_Revision_Bank.pdf](../GATE_DA_ML_Revision_Bank.pdf)
- **All Revision Banks:** [Pyqs/README.md](../README.md)
- **Master Study Roadmap:** [INDEX.md](../../INDEX.md)
