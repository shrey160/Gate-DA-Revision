# Machine Learning (`ml`) — Active-Recall Flashcards

> **GATE 2027 DA • Section 6 • Roadmap Stage 5**
>
> **24 Concept & Formula Cards** • **16 Worked Revision Checkpoints (Q1–Q16)** • **8 Syllabus Modules (M1–M8)**

---

## How to Use This Deck

1. Read each card's **Front Prompt** and explain the mechanism, formula, and geometric intuition aloud before reading the core content.
2. Study the **Why it works** intuition block before memorizing the formulas and **Exam Trap**.
3. Attempt the embedded [Checkpoints Q1–Q16](./checkpoints/README.md) with the `<details>` answer collapsed, solve by hand, then verify.
4. Immediately drill matching practice questions in the [ML 60 Q&A Revision Bank](../../Pyqs/ml/README.md).

> **Master First (from Roadmap):** Watch **loss scaling** (summed vs. averaged objective in Ridge/Logistic), **feature scaling sensitivity** (Ridge, k-NN, SVM, MLP, k-Means, PCA vs. scale-invariant Decision Trees & Naive Bayes), and **fold-isolated preprocessing** (fit scalers/PCA strictly inside each training fold to prevent data leakage).

---

## Syllabus Scope Note

Covers all official topics in **GATE 2027 DA Section 6 (Machine Learning)**:
- **Supervised Learning:** Simple/Multiple Linear Regression, Ridge Regression, Logistic Regression, k-NN, Naive Bayes, Linear Discriminant Analysis (LDA), Support Vector Machines (SVM), Decision Trees, Bias–Variance Trade-off, Cross-Validation, and Multi-Layer Perceptron (MLP).
- **Unsupervised Learning:** k-Means, k-Medoids, Hierarchical Clustering, and Principal Component Analysis (PCA).

> **Excluded / Out of Scope:** Ensemble methods (Random Forests, Boosting/AdaBoost/XGBoost), CNNs/RNNs/Transformers, and Reinforcement Learning are outside the official GATE 2027 DA Section 6 syllabus and are omitted to keep revision strictly high-yield.

---

## Cross-Subject Connections ("Pulls Together")

Machine Learning sits inside **Layer 3 (Intelligent Systems Synthesis)** of the [Master Study Roadmap](../../INDEX.md), combining tools from Stages 1–4 and bridging into AI (Stage 6):

| Upstream / Downstream Subject | Concept Bridge | Where It Appears in ML |
| :--- | :--- | :--- |
| **Engineering Mathematics** ([Maths Deck](../maths/README.md)) | Bayes' theorem & conditioning ([Card 03](../maths/card-03/README.md)), Eigenvalues & PSD ([Card 13](../maths/card-13/README.md)), SVD `A = UΣVᵀ` ([Card 15](../maths/card-15/README.md)), Multivariate Calculus & Convexity | [Card 02](./card-02/README.md) (OLS projection), [Card 03](./card-03/README.md) (Ridge invertibility), [Card 08](./card-08/README.md) (Naive Bayes), [Card 09](./card-09/README.md) (LDA), [Card 20](./card-20/README.md) (Backprop), [Card 23](./card-23/README.md) (PCA via SVD) |
| **DBMS & Warehousing** ([DBMS Deck](../dbms-warehousing/README.md)) | Data types, Min–Max / Z-score scaling ([Card 16](../dbms-warehousing/card-16/README.md)), Normalization & Leakage awareness | [Card 03](./card-03/README.md) (Ridge scaling), [Card 07](./card-07/README.md) (k-NN distances), [Card 12](./card-12/README.md) (SVM kernels), [Card 17](./card-17/README.md) (CV leakage), [Card 21](./card-21/README.md) (k-Means), [Card 23](./card-23/README.md) (PCA), [Card 24](./card-24/README.md) (scaling summary) |
| **Python & DSA** ([Python/DSA Deck](../python-dsa/README.md)) | Trees, heaps, distance/graph thinking & time/space complexity | [Card 07](./card-07/README.md) (k-NN query cost), [Cards 13–15](./card-13/README.md) (Decision Trees), [Card 22](./card-22/README.md) (MST/Kruskal's equivalence for Single-Linkage) |
| **Artificial Intelligence** ([AI Deck](../ai/README.md)) | Probabilistic reasoning, independence & conditional models | [Card 08](./card-08/README.md) (Naive Bayes as a simple Bayes Net) → [AI Bayesian Networks, d-Separation, VE & Gibbs](../ai/README.md) |

---

## Module Overview (M1–M8)

| Module | GATE DA Section 6 Topic Coverage | Flashcards | Checkpoints |
| :---: | :--- | :---: | :---: |
| **M1** | Simple Linear, Multiple Linear & Ridge Regression | Cards 01–03 | [Q1](./checkpoints/README.md#checkpoint-q1) – [Q2](./checkpoints/README.md#checkpoint-q2) |
| **M2** | Logistic Regression & Classification / Regression Metrics | Cards 04–06 | [Q3](./checkpoints/README.md#checkpoint-q3) – [Q4](./checkpoints/README.md#checkpoint-q4) |
| **M3** | k-NN, Naive Bayes & Linear Discriminant Analysis (LDA) | Cards 07–09 | [Q5](./checkpoints/README.md#checkpoint-q5) – [Q6](./checkpoints/README.md#checkpoint-q6) |
| **M4** | Support Vector Machines (Hard/Soft Margin, Dual & Kernels) | Cards 10–12 | [Q7](./checkpoints/README.md#checkpoint-q7) – [Q8](./checkpoints/README.md#checkpoint-q8) |
| **M5** | Decision Trees, Impurity Criteria & Pruning | Cards 13–15 | [Q9](./checkpoints/README.md#checkpoint-q9) – [Q10](./checkpoints/README.md#checkpoint-q10) |
| **M6** | Bias–Variance Trade-Off & Cross-Validation (k-Fold, LOOCV) | Cards 16–17 | [Q11](./checkpoints/README.md#checkpoint-q11) – [Q12](./checkpoints/README.md#checkpoint-q12) |
| **M7** | Multi-Layer Perceptron (MLP), Activations & Backpropagation | Cards 18–20 | [Q13](./checkpoints/README.md#checkpoint-q13) – [Q14](./checkpoints/README.md#checkpoint-q14) |
| **M8** | Unsupervised Learning: k-Means, k-Medoids, Hierarchical & PCA | Cards 21–24 | [Q15](./checkpoints/README.md#checkpoint-q15) – [Q16](./checkpoints/README.md#checkpoint-q16) |

---

## Complete Card Index (Cards 01–24)

| Card | Module | Title | Checkpoint(s) |
| :---: | :---: | :--- | :---: |
| [Card 01](./card-01/README.md) | M1 | Simple Linear Regression (OLS) | [Q1](./checkpoints/README.md#checkpoint-q1) |
| [Card 02](./card-02/README.md) | M1 | Multiple Linear Regression & Geometry of OLS | — |
| [Card 03](./card-03/README.md) | M1 | Ridge Regression (L2 Regularization) | [Q2](./checkpoints/README.md#checkpoint-q2) |
| [Card 04](./card-04/README.md) | M2 | Logistic Regression: Sigmoid, Log-Odds & Decision Boundary | [Q3](./checkpoints/README.md#checkpoint-q3) |
| [Card 05](./card-05/README.md) | M2 | Binary Cross-Entropy (Log-Loss), MLE & Separable Data | [Q3](./checkpoints/README.md#checkpoint-q3) |
| [Card 06](./card-06/README.md) | M2 | Classification & Regression Evaluation Metrics | [Q4](./checkpoints/README.md#checkpoint-q4) |
| [Card 07](./card-07/README.md) | M3 | k-Nearest Neighbour (k-NN) | [Q5](./checkpoints/README.md#checkpoint-q5) |
| [Card 08](./card-08/README.md) | M3 | Naive Bayes Classifier & Laplace Smoothing | [Q6](./checkpoints/README.md#checkpoint-q6) |
| [Card 09](./card-09/README.md) | M3 | Linear Discriminant Analysis (LDA) vs PCA | — |
| [Card 10](./card-10/README.md) | M4 | Hard-Margin SVM & Geometric Margin | [Q7](./checkpoints/README.md#checkpoint-q7) |
| [Card 11](./card-11/README.md) | M4 | Soft-Margin SVM, Slack Variables & Hinge Loss | [Q7](./checkpoints/README.md#checkpoint-q7) |
| [Card 12](./card-12/README.md) | M4 | SVM Dual Formulation, KKT Conditions & Kernel Trick | [Q8](./checkpoints/README.md#checkpoint-q8) |
| [Card 13](./card-13/README.md) | M5 | Impurity Measures: Entropy, Gini Index & Information Gain | [Q9](./checkpoints/README.md#checkpoint-q9) |
| [Card 14](./card-14/README.md) | M5 | Gain Ratio, Continuous Features & Regression Trees | [Q10](./checkpoints/README.md#checkpoint-q10) |
| [Card 15](./card-15/README.md) | M5 | Overfitting in Decision Trees & Pruning | — |
| [Card 16](./card-16/README.md) | M6 | Bias–Variance Trade-Off & Learning Curves | [Q11](./checkpoints/README.md#checkpoint-q11) |
| [Card 17](./card-17/README.md) | M6 | Cross-Validation: k-Fold, Stratified & LOOCV | [Q12](./checkpoints/README.md#checkpoint-q12) |
| [Card 18](./card-18/README.md) | M7 | Perceptron, XOR Limit & MLP Architecture | [Q13](./checkpoints/README.md#checkpoint-q13) |
| [Card 19](./card-19/README.md) | M7 | Activation Functions, Derivatives & Vanishing Gradients | — |
| [Card 20](./card-20/README.md) | M7 | Backpropagation, Chain Rule & Gradient Descent Variants | [Q14](./checkpoints/README.md#checkpoint-q14) |
| [Card 21](./card-21/README.md) | M8 | k-Means & k-Medoids Clustering | [Q15](./checkpoints/README.md#checkpoint-q15) |
| [Card 22](./card-22/README.md) | M8 | Hierarchical Clustering & Linkage Criteria | [Q15](./checkpoints/README.md#checkpoint-q15) |
| [Card 23](./card-23/README.md) | M8 | Principal Component Analysis (PCA): Variance & Error Views | [Q16](./checkpoints/README.md#checkpoint-q16) |
| [Card 24](./card-24/README.md) | M8 | Master Model Comparison (GATE DA Quick-Recall) | — |

---

## Quick Navigation

- **Worked Checkpoints:** [Q1–Q16 Checkpoints](./checkpoints/README.md)
- **Practice Bank (60 Qs):** [Pyqs/ml/README.md](../../Pyqs/ml/README.md)
- **Source PDF:** [GATE_DA_ML_Flashcards.pdf](../GATE_DA_ML_Flashcards.pdf)
- **All Flashcard Decks:** [Flashcards/README.md](../README.md)
- **Master Roadmap:** [INDEX.md](../../INDEX.md)

*Aligned to the official IIT Madras GATE 2027 DA Syllabus (Section 6 — Machine Learning).*
