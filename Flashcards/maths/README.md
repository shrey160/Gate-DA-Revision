# Engineering Mathematics (`maths`) — Active-Recall Flashcards

> **Stage 1 of GATE DA 2027 Roadmap** • Sections 1–3 (Probability & Statistics, Linear Algebra, Calculus & Optimization)
>
> **21 Concept & Formula Cards** • **16 Revision Checkpoints (Q1–Q16)** • **8 Modules (M1–M8)**

---

## Quick Navigation

- **Checkpoints (Q1–Q16):** [checkpoints/README.md](./checkpoints/README.md)
- **Master Formula Cheatsheet (Desk Reference):** [Pyqs/maths/cheatsheet.md](../../Pyqs/maths/cheatsheet.md)
- **Revision Bank (126 Qs: `p01–p46`, `l01–l40`, `c01–c40`):** [Pyqs/maths/README.md](../../Pyqs/maths/README.md)
- **Original Source PDF:** [GATE_DA_Maths_Flashcards.pdf](../GATE_DA_Maths_Flashcards.pdf)
- **Master Roadmap:** [INDEX.md](../../INDEX.md)

---

## Study Guidance & Syllabus Scope

- **How to use this deck:** Read each card's **Front Prompt** and derive or recall the theorem, identity, or formula *before* reading the **Core Card Content**. On every checkpoint (`Q1–Q16`), solve the problem on paper before opening the `<details>` answer block.
- **Master First tip:** Keep [Pyqs/maths/cheatsheet.md](../../Pyqs/maths/cheatsheet.md) open as a desk reference while advancing through Machine Learning (`ml`) and Artificial Intelligence (`ai`).
- **Syllabus Scope Note:** Covers all named topics in the official GATE 2027 DA Syllabus (IIT Madras) for **Section 1 (Probability & Statistics)**, **Section 2 (Linear Algebra)**, and **Section 3 (Calculus & Optimization)**. **Section 3 is strictly single-variable calculus and single-variable optimization**—multivariable vector calculus is outside DA Section 3.
- **Feeds Into:**
  - **Machine Learning ([ml/](../ml/README.md)):** Eigenvalues & SVD → PCA ([ML Card 23](../ml/card-23/README.md)), PSD / Ridge invertibility ([ML Card 03](../ml/card-03/README.md)), Bayes & Gaussians → Naive Bayes ([ML Card 08](../ml/card-08/README.md)) & LDA ([ML Card 09](../ml/card-09/README.md)), convexity & 1D gradient descent → optimization & loss minimization.
  - **Artificial Intelligence ([ai/](../ai/README.md)):** Conditional probability, independence & Bayes' Theorem → Bayesian Networks, d-separation, Variable Elimination & Gibbs sampling ([AI Cards 17–21](../ai/README.md)).
  - **General Aptitude ([general-aptitude/](../general-aptitude/README.md)):** Counting, combinatorics & basic probability → Quantitative Aptitude speed questions.
  - **DBMS & Warehousing ([dbms-warehousing/](../dbms-warehousing/README.md)):** Mean, variance & standard deviation → Z-score standardization ([DBMS Card 16](../dbms-warehousing/card-16/README.md)).

---

## Module Map (M1–M8)

| Module | Syllabus Section & Topic Area (GATE DA Sections 1–3) | Flashcards | Checkpoints |
| :---: | :--- | :--- | :--- |
| **M1** | Sec 1: Counting, Probability Axioms, Conditional Prob & Bayes | [Cards 01–03](#complete-card-index) | [Q1–Q2](./checkpoints/README.md#checkpoint-q1) |
| **M2** | Sec 1: Random Variables, Expectation, Variance & Joint Distributions | [Cards 04–05](#complete-card-index) | [Q3–Q4](./checkpoints/README.md#checkpoint-q3) |
| **M3** | Sec 1: Standard Distributions, CLT, Confidence Intervals & Tests | [Cards 06–08](#complete-card-index) | [Q5–Q6](./checkpoints/README.md#checkpoint-q5) |
| **M4** | Sec 2: Vector Spaces, Rank-Nullity, Matrices, Systems & LU | [Cards 09–11](#complete-card-index) | [Q7–Q8](./checkpoints/README.md#checkpoint-q7) |
| **M5** | Sec 2: Projections, Eigenvalues, Quadratic Forms & SVD | [Cards 12–15](#complete-card-index) | [Q9–Q10](./checkpoints/README.md#checkpoint-q9) |
| **M6** | Sec 3: Limits, L'Hôpital's Rule, Continuity & Differentiability | [Cards 16–17](#complete-card-index) | [Q11–Q12](./checkpoints/README.md#checkpoint-q11) |
| **M7** | Sec 3: Mean Value Theorems & Taylor / Maclaurin Series | [Cards 18–19](#complete-card-index) | [Q13](./checkpoints/README.md#checkpoint-q13) |
| **M8** | Sec 3: Maxima, Minima, Convexity & Single-Variable Optimization | [Cards 20–21](#complete-card-index) | [Q14–Q16](./checkpoints/README.md#checkpoint-q14) |

---

## Complete Card Index

| Card | Title | Module | Page | Checkpoint(s) | Key PYQs |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **01** | [Counting Principles & Combinatorics](./card-01/README.md) | M1 | 2 | [Q1](./checkpoints/README.md#checkpoint-q1) | `p01`, `p02`, `p03` |
| **02** | [Probability Axioms, Independence vs Mutual Exclusivity](./card-02/README.md) | M1 | 2 | [Q1](./checkpoints/README.md#checkpoint-q1) | `p04`, `p05`, `p06`, `p08` |
| **03** | [Law of Total Probability & Bayes' Theorem](./card-03/README.md) | M1 | 2 | [Q2](./checkpoints/README.md#checkpoint-q2) | `p07`, `p08`, `p09` |
| **04** | [PMF, PDF, CDF, Expectation & Variance](./card-04/README.md) | M2 | 3 | [Q3](./checkpoints/README.md#checkpoint-q3) | `p10`, `p11`, `p15`, `p16`, `p18` |
| **05** | [Joint, Marginal, Conditional, Covariance & Correlation](./card-05/README.md) | M2 | 3 | [Q4](./checkpoints/README.md#checkpoint-q4) | `p12`, `p13`, `p14`, `p19`, `p20`, `p41`, `p42` |
| **06** | [Master Table of Standard Distributions](./card-06/README.md) | M3 | 4 | [Q5](./checkpoints/README.md#checkpoint-q5) | `p21`–`p27` |
| **07** | [Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](./card-07/README.md) | M3 | 4 | [Q6](./checkpoints/README.md#checkpoint-q6) | `p28`, `p30`–`p35`, `p43`–`p46` |
| **08** | [Hypothesis Testing ($Z$, $t$ & $\chi^2$ Tests)](./card-08/README.md) | M3 | 5 | [Q6](./checkpoints/README.md#checkpoint-q6) | `p29`, `p36`–`p40` |
| **09** | [Vector Spaces, Basis & Rank-Nullity Theorem](./card-09/README.md) | M4 | 5 | [Q7](./checkpoints/README.md#checkpoint-q7) | `l01`–`l04`, `l13`, `l24`, `l31`, `l39` |
| **10** | [Determinants, Trace & Special Matrices](./card-10/README.md) | M4 | 6 | [Q8](./checkpoints/README.md#checkpoint-q8) | `l06`, `l11`, `l12`, `l23`, `l25`, `l33`, `l38` |
| **11** | [Systems of Linear Equations ($Ax = b$) & LU Decomposition](./card-11/README.md) | M4 | 6 | [Q7](./checkpoints/README.md#checkpoint-q7) | `l09`, `l10`, `l14`, `l20`, `l28`, `l29` |
| **12** | [Orthogonal Projections & Least Squares](./card-12/README.md) | M5 | 7 | [Q10](./checkpoints/README.md#checkpoint-q10) | `l05`, `l18`, `l19`, `l26`, `l27`, `l35`, `l37` |
| **13** | [Eigenvalues, Cayley–Hamilton & Diagonalization](./card-13/README.md) | M5 | 7 | [Q9](./checkpoints/README.md#checkpoint-q9) | `l15`, `l16`, `l17`, `l34` |
| **14** | [Quadratic Forms & Definiteness](./card-14/README.md) | M5 | 7 | Module 5: [Q9](./checkpoints/README.md#checkpoint-q9), [Q10](./checkpoints/README.md#checkpoint-q10) | `l07`, `l08`, `l32`, `l34` |
| **15** | [Singular Value Decomposition (SVD)](./card-15/README.md) | M5 | 8 | [Q10](./checkpoints/README.md#checkpoint-q10) | `l21`, `l22`, `l30`, `l36`, `l40` |
| **16** | [Standard Limits & L'Hôpital's Rule](./card-16/README.md) | M6 | 8 | [Q11](./checkpoints/README.md#checkpoint-q11) | `c03`–`c08` |
| **17** | [Continuity, Differentiability & Leibniz Integral Rule](./card-17/README.md) | M6 | 9 | [Q12](./checkpoints/README.md#checkpoint-q12) | `c09`–`c18`, `c39` |
| **18** | [Rolle's, Lagrange & Cauchy Mean Value Theorems](./card-18/README.md) | M7 | 9 | [Q13](./checkpoints/README.md#checkpoint-q13) | `c19`, `c20` |
| **19** | [Taylor & Maclaurin Series + Standard Expansions](./card-19/README.md) | M7 | 10 | [Q13](./checkpoints/README.md#checkpoint-q13) | `c21`–`c27` |
| **20** | [Critical Points, Derivative Tests & Global Extrema](./card-20/README.md) | M8 | 10 | [Q14](./checkpoints/README.md#checkpoint-q14), [Q15](./checkpoints/README.md#checkpoint-q15) | `c28`–`c31`, `c33`, `c34`, `c40` |
| **21** | [Convexity, Concavity & Jensen's Inequality](./card-21/README.md) | M8 | 11 | [Q16](./checkpoints/README.md#checkpoint-q16) | `c32`, `c35`–`c38` |

---

*Source: `GATE_DA_Maths_Flashcards.pdf` (11 pages), aligned to official GATE 2027 DA Syllabus (IIT Madras, Sections 1–3).*
