# Engineering Mathematics — 126 Q&A Revision Bank (`maths`)

> **Stage 1 of the GATE DA 2027 Roadmap** (Sections 1–3) • **126 Worked Questions** (`P01–P46`, `L01–L40`, `C01–C40`) + **1-Page Master Formula Cheatsheet**
>
> **How to use this bank:** Scan the [Master Formula Cheatsheet](./cheatsheet.md) first for a 3-minute warm-up, then drill each question with its `<details>` answer collapsed. Every calculation, edge case, and MSQ trap is explained immediately inline.

| Quick Links | |
| :--- | :--- |
| **Formula Cheatsheet** | [cheatsheet.md](./cheatsheet.md) (Page 2 Rapid-Reference Warm-Up) |
| **Matching Flashcards** | [Flashcards/maths/](../../Flashcards/maths/README.md) (21 cards + 16 checkpoints) |
| **Original PDF** | [GATE_DA_Maths_Revision_Bank.pdf](../GATE_DA_Maths_Revision_Bank.pdf) (20 pp) |
| **Master Roadmap** | [INDEX.md](../../INDEX.md) |

*Conventions: All matrices are real; trig arguments are in radians; `ln` denotes natural log.*

---

## Parts Overview

| Part | Subject Area (GATE DA Sections 1–3) | Card IDs | Count | Pages |
| :--- | :--- | :--- | :---: | :---: |
| **Cheatsheet** | Rapid-Reference Formula Sheet (Prob/Stats, LinAlg, Calculus) | [cheatsheet.md](./cheatsheet.md) | All 3 Areas | p. 2 |
| **Part I** | Probability & Statistics (Counting, Bayes, RVs, CLT, CIs, Tests) | `P01` – `P46` | 46 Qs | pp. 3–9 |
| **Part II** | Linear Algebra (Subspaces, Rank, Det, Eigen, Projections, SVD) | `L01` – `L40` | 40 Qs | pp. 9–15 |
| **Part III** | Calculus & Optimization (Limits, Diff, MVT, Taylor, Extrema, Convexity) | `C01` – `C40` | 40 Qs | pp. 15–20 |

---

## Part I — Probability & Statistics (`P01–P46`)

| ID | Topic | Type | Difficulty | Page | Concept Card(s) |
| :--- | :--- | :---: | :---: | :---: | :--- |
| [P01](./p01/README.md) | Counting: Committee Selection | `NAT` | `FOUNDATION` | p.3 | [Card 01](../../Flashcards/maths/card-01/README.md) |
| [P02](./p02/README.md) | Arrangements with Repetition | `MCQ` | `STANDARD` | p.3 | [Card 01](../../Flashcards/maths/card-01/README.md) |
| [P03](./p03/README.md) | Counting & Inclusion-Exclusion | `MSQ` | `STANDARD` | p.3 | [Card 01](../../Flashcards/maths/card-01/README.md) |
| [P04](./p04/README.md) | Probability Axioms | `MCQ` | `FOUNDATION` | p.3 | [Card 02](../../Flashcards/maths/card-02/README.md) |
| [P05](./p05/README.md) | Mutual Exclusion vs Independence | `MSQ` | `STANDARD` | p.3 | [Card 02](../../Flashcards/maths/card-02/README.md) |
| [P06](./p06/README.md) | Independence | `NAT` | `FOUNDATION` | p.3 | [Card 02](../../Flashcards/maths/card-02/README.md) |
| [P07](./p07/README.md) | Bayes' Theorem | `NAT` | `STANDARD` | p.3 | [Card 03](../../Flashcards/maths/card-03/README.md) |
| [P08](./p08/README.md) | Conditional Probability | `MCQ` | `FOUNDATION` | p.4 | [Card 02](../../Flashcards/maths/card-02/README.md), [Card 03](../../Flashcards/maths/card-03/README.md) |
| [P09](./p09/README.md) | Total Probability & Bayes | `MSQ` | `STANDARD` | p.4 | [Card 03](../../Flashcards/maths/card-03/README.md) |
| [P10](./p10/README.md) | PMF and CDF | `NAT` | `FOUNDATION` | p.4 | [Card 04](../../Flashcards/maths/card-04/README.md) |
| [P11](./p11/README.md) | PDF and CDF | `MCQ` | `STANDARD` | p.4 | [Card 04](../../Flashcards/maths/card-04/README.md) |
| [P12](./p12/README.md) | Conditional PDF | `NAT` | `CHALLENGE` | p.4 | [Card 05](../../Flashcards/maths/card-05/README.md) |
| [P13](./p13/README.md) | Law of Total Expectation | `NAT` | `STANDARD` | p.4 | [Card 05](../../Flashcards/maths/card-05/README.md) |
| [P14](./p14/README.md) | Law of Total Variance | `MSQ` | `CHALLENGE` | p.4 | [Card 05](../../Flashcards/maths/card-05/README.md) |
| [P15](./p15/README.md) | Variance from PMF | `NAT` | `STANDARD` | p.4 | [Card 04](../../Flashcards/maths/card-04/README.md) |
| [P16](./p16/README.md) | Descriptive Statistics | `MCQ` | `FOUNDATION` | p.5 | [Card 04](../../Flashcards/maths/card-04/README.md) |
| [P17](./p17/README.md) | Median, Mode & Mean | `MSQ` | `FOUNDATION` | p.5 | [Card 04](../../Flashcards/maths/card-04/README.md) |
| [P18](./p18/README.md) | Population Variance | `NAT` | `STANDARD` | p.5 | [Card 04](../../Flashcards/maths/card-04/README.md) |
| [P19](./p19/README.md) | Covariance & Correlation | `NAT` | `STANDARD` | p.5 | [Card 05](../../Flashcards/maths/card-05/README.md) |
| [P20](./p20/README.md) | Covariance & Variance of Sums | `MSQ` | `CHALLENGE` | p.5 | [Card 05](../../Flashcards/maths/card-05/README.md) |
| [P21](./p21/README.md) | Binomial Distribution | `NAT` | `FOUNDATION` | p.5 | [Card 06](../../Flashcards/maths/card-06/README.md) |
| [P22](./p22/README.md) | Poisson Distribution | `MCQ` | `STANDARD` | p.5 | [Card 06](../../Flashcards/maths/card-06/README.md) |
| [P23](./p23/README.md) | Discrete Uniform Distribution | `MSQ` | `FOUNDATION` | p.6 | [Card 06](../../Flashcards/maths/card-06/README.md) |
| [P24](./p24/README.md) | Exponential Distribution | `NAT` | `STANDARD` | p.6 | [Card 06](../../Flashcards/maths/card-06/README.md) |
| [P25](./p25/README.md) | Continuous Uniform Distribution | `MCQ` | `FOUNDATION` | p.6 | [Card 06](../../Flashcards/maths/card-06/README.md) |
| [P26](./p26/README.md) | Normal Distribution | `NAT` | `STANDARD` | p.6 | [Card 06](../../Flashcards/maths/card-06/README.md) |
| [P27](./p27/README.md) | Standard Normal Symmetry | `MSQ` | `STANDARD` | p.6 | [Card 06](../../Flashcards/maths/card-06/README.md) |
| [P28](./p28/README.md) | Student t Statistic | `NAT` | `STANDARD` | p.6 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P29](./p29/README.md) | Chi-Square Statistic | `MCQ` | `STANDARD` | p.6 | [Card 08](../../Flashcards/maths/card-08/README.md) |
| [P30](./p30/README.md) | t vs Chi-Square Distributions | `MSQ` | `CHALLENGE` | p.7 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P31](./p31/README.md) | Central Limit Theorem (Mean) | `NAT` | `STANDARD` | p.7 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P32](./p32/README.md) | Central Limit Theorem (Sum) | `MCQ` | `CHALLENGE` | p.7 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P33](./p33/README.md) | Confidence Interval (Known $\sigma$) | `NAT` | `STANDARD` | p.7 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P34](./p34/README.md) | Confidence Interval (Unknown $\sigma$) | `MCQ` | `STANDARD` | p.7 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P35](./p35/README.md) | Wald CI for Proportion | `NAT` | `CHALLENGE` | p.7 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P36](./p36/README.md) | One-Sample Z Test | `MCQ` | `STANDARD` | p.7 | [Card 08](../../Flashcards/maths/card-08/README.md) |
| [P37](./p37/README.md) | One-Sample t Test | `NAT` | `STANDARD` | p.8 | [Card 08](../../Flashcards/maths/card-08/README.md) |
| [P38](./p38/README.md) | Chi-Square Goodness-of-Fit | `NAT` | `CHALLENGE` | p.8 | [Card 08](../../Flashcards/maths/card-08/README.md) |
| [P39](./p39/README.md) | Chi-Square Test of Independence | `MCQ` | `CHALLENGE` | p.8 | [Card 08](../../Flashcards/maths/card-08/README.md) |
| [P40](./p40/README.md) | Chi-Square Test of Variance | `MSQ` | `CHALLENGE` | p.8 | [Card 08](../../Flashcards/maths/card-08/README.md) |
| [P41](./p41/README.md) | Joint PMF & Conditional | `NAT` | `STANDARD` | p.8 | [Card 05](../../Flashcards/maths/card-05/README.md) |
| [P42](./p42/README.md) | Conditional Expectation | `NAT` | `CHALLENGE` | p.8 | [Card 05](../../Flashcards/maths/card-05/README.md) |
| [P43](./p43/README.md) | Student t Moments | `MCQ` | `CHALLENGE` | p.8 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P44](./p44/README.md) | Confidence Interval Interpretation | `MSQ` | `CHALLENGE` | p.9 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P45](./p45/README.md) | Confidence Interval for Variance | `NAT` | `CHALLENGE` | p.9 | [Card 07](../../Flashcards/maths/card-07/README.md) |
| [P46](./p46/README.md) | CLT Conditions | `MSQ` | `CHALLENGE` | p.9 | [Card 07](../../Flashcards/maths/card-07/README.md) |

---

## Part II — Linear Algebra (`L01–L40`)

| ID | Topic | Type | Difficulty | Page | Concept Card(s) |
| :--- | :--- | :---: | :---: | :---: | :--- |
| [L01](./l01/README.md) | Vector Spaces & Subspaces | `MCQ` | `FOUNDATION` | p.9 | [Card 09](../../Flashcards/maths/card-09/README.md) |
| [L02](./l02/README.md) | Subspaces of Polynomials | `MSQ` | `STANDARD` | p.9 | [Card 09](../../Flashcards/maths/card-09/README.md) |
| [L03](./l03/README.md) | Linear Dependence | `NAT` | `STANDARD` | p.9 | [Card 09](../../Flashcards/maths/card-09/README.md) |
| [L04](./l04/README.md) | Coordinates in a Basis | `MCQ` | `STANDARD` | p.10 | [Card 09](../../Flashcards/maths/card-09/README.md) |
| [L05](./l05/README.md) | Orthogonal Projection Matrices | `MSQ` | `FOUNDATION` | p.10 | [Card 12](../../Flashcards/maths/card-12/README.md) |
| [L06](./l06/README.md) | Partition (Block) Matrices | `MSQ` | `STANDARD` | p.10 | [Card 10](../../Flashcards/maths/card-10/README.md) |
| [L07](./l07/README.md) | Quadratic Forms | `MCQ` | `FOUNDATION` | p.10 | [Card 14](../../Flashcards/maths/card-14/README.md) |
| [L08](./l08/README.md) | Quadratic Form PSD Threshold | `NAT` | `CHALLENGE` | p.10 | [Card 14](../../Flashcards/maths/card-14/README.md) |
| [L09](./l09/README.md) | Linear Systems Consistency | `MCQ` | `STANDARD` | p.10 | [Card 11](../../Flashcards/maths/card-11/README.md) |
| [L10](./l10/README.md) | Gaussian Elimination | `NAT` | `STANDARD` | p.11 | [Card 11](../../Flashcards/maths/card-11/README.md) |
| [L11](./l11/README.md) | Determinant Scaling | `MCQ` | `FOUNDATION` | p.11 | [Card 10](../../Flashcards/maths/card-10/README.md) |
| [L12](./l12/README.md) | 3×3 Determinant | `NAT` | `STANDARD` | p.11 | [Card 10](../../Flashcards/maths/card-10/README.md) |
| [L13](./l13/README.md) | Rank–Nullity Theorem | `MCQ` | `FOUNDATION` | p.11 | [Card 09](../../Flashcards/maths/card-09/README.md) |
| [L14](./l14/README.md) | Rank Deficiency Parameter | `NAT` | `CHALLENGE` | p.11 | [Card 11](../../Flashcards/maths/card-11/README.md) |
| [L15](./l15/README.md) | Eigenvalues of Triangular Matrix | `MCQ` | `FOUNDATION` | p.11 | [Card 13](../../Flashcards/maths/card-13/README.md) |
| [L16](./l16/README.md) | Diagonalizability | `MCQ` | `CHALLENGE` | p.11 | [Card 13](../../Flashcards/maths/card-13/README.md) |
| [L17](./l17/README.md) | Eigenvalues of Matrix Polynomial | `NAT` | `STANDARD` | p.11 | [Card 13](../../Flashcards/maths/card-13/README.md) |
| [L18](./l18/README.md) | Projection onto a Line | `NAT` | `STANDARD` | p.12 | [Card 12](../../Flashcards/maths/card-12/README.md) |
| [L19](./l19/README.md) | Least Squares Estimate | `MCQ` | `STANDARD` | p.12 | [Card 12](../../Flashcards/maths/card-12/README.md) |
| [L20](./l20/README.md) | LU Decomposition with Pivoting | `MCQ` | `CHALLENGE` | p.12 | [Card 11](../../Flashcards/maths/card-11/README.md) |
| [L21](./l21/README.md) | Largest Singular Value | `NAT` | `STANDARD` | p.12 | [Card 15](../../Flashcards/maths/card-15/README.md) |
| [L22](./l22/README.md) | Pseudoinverse Spectral Norm | `MCQ` | `CHALLENGE` | p.12 | [Card 15](../../Flashcards/maths/card-15/README.md) |
| [L23](./l23/README.md) | Idempotent Matrices | `MSQ` | `STANDARD` | p.12 | [Card 10](../../Flashcards/maths/card-10/README.md) |
| [L24](./l24/README.md) | Intersection of Subspaces | `NAT` | `STANDARD` | p.12 | [Card 09](../../Flashcards/maths/card-09/README.md) |
| [L25](./l25/README.md) | Rank-1 Update Determinant | `MCQ` | `CHALLENGE` | p.13 | [Card 10](../../Flashcards/maths/card-10/README.md) |
| [L26](./l26/README.md) | Least-Squares Residual Orthogonality | `MCQ` | `STANDARD` | p.13 | [Card 12](../../Flashcards/maths/card-12/README.md) |
| [L27](./l27/README.md) | Trace of Orthogonal Projection | `NAT` | `STANDARD` | p.13 | [Card 12](../../Flashcards/maths/card-12/README.md) |
| [L28](./l28/README.md) | Unique Solution Condition | `MCQ` | `CHALLENGE` | p.13 | [Card 11](../../Flashcards/maths/card-11/README.md) |
| [L29](./l29/README.md) | LU Factorization Properties | `MSQ` | `STANDARD` | p.13 | [Card 11](../../Flashcards/maths/card-11/README.md) |
| [L30](./l30/README.md) | Eigenvalues of $A^T A$ from SVD | `MCQ` | `CHALLENGE` | p.13 | [Card 15](../../Flashcards/maths/card-15/README.md) |
| [L31](./l31/README.md) | Dimension of Span | `NAT` | `CHALLENGE` | p.13 | [Card 09](../../Flashcards/maths/card-09/README.md) |
| [L32](./l32/README.md) | Semidefinite Quadratic Form | `MCQ` | `STANDARD` | p.14 | [Card 14](../../Flashcards/maths/card-14/README.md) |
| [L33](./l33/README.md) | Orthogonal Matrices | `MSQ` | `CHALLENGE` | p.14 | [Card 10](../../Flashcards/maths/card-10/README.md) |
| [L34](./l34/README.md) | Symmetric Positive Definite (SPD) | `MSQ` | `STANDARD` | p.14 | [Card 13](../../Flashcards/maths/card-13/README.md), [Card 14](../../Flashcards/maths/card-14/README.md) |
| [L35](./l35/README.md) | Orthogonal Projection Residual | `NAT` | `CHALLENGE` | p.14 | [Card 12](../../Flashcards/maths/card-12/README.md) |
| [L36](./l36/README.md) | Nullity from Singular Values | `NAT` | `CHALLENGE` | p.14 | [Card 15](../../Flashcards/maths/card-15/README.md) |
| [L37](./l37/README.md) | Oblique vs Orthogonal Projection | `MCQ` | `CHALLENGE` | p.14 | [Card 12](../../Flashcards/maths/card-12/README.md) |
| [L38](./l38/README.md) | Block Triangular Determinant | `NAT` | `STANDARD` | p.14 | [Card 10](../../Flashcards/maths/card-10/README.md) |
| [L39](./l39/README.md) | Four Fundamental Subspaces | `MSQ` | `CHALLENGE` | p.15 | [Card 09](../../Flashcards/maths/card-09/README.md) |
| [L40](./l40/README.md) | Full SVD Dimensions | `MCQ` | `CHALLENGE` | p.15 | [Card 15](../../Flashcards/maths/card-15/README.md) |

---

## Part III — Calculus & Optimization (`C01–C40`)

| ID | Topic | Type | Difficulty | Page | Concept Card(s) |
| :--- | :--- | :---: | :---: | :---: | :--- |
| [C01](./c01/README.md) | Function Domain | `MCQ` | `FOUNDATION` | p.15 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C02](./c02/README.md) | Function Range | `MCQ` | `FOUNDATION` | p.15 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C03](./c03/README.md) | Removable-Discontinuity Limit | `NAT` | `FOUNDATION` | p.15 | [Card 16](../../Flashcards/maths/card-16/README.md) |
| [C04](./c04/README.md) | Two-Sided Limit Existence | `MCQ` | `FOUNDATION` | p.15 | [Card 16](../../Flashcards/maths/card-16/README.md) |
| [C05](./c05/README.md) | Trigonometric Limit | `NAT` | `FOUNDATION` | p.15 | [Card 16](../../Flashcards/maths/card-16/README.md) |
| [C06](./c06/README.md) | Logarithmic Limit | `NAT` | `STANDARD` | p.16 | [Card 16](../../Flashcards/maths/card-16/README.md) |
| [C07](./c07/README.md) | Limit at Infinity | `MCQ` | `FOUNDATION` | p.16 | [Card 16](../../Flashcards/maths/card-16/README.md) |
| [C08](./c08/README.md) | Cosine Limit | `NAT` | `STANDARD` | p.16 | [Card 16](../../Flashcards/maths/card-16/README.md) |
| [C09](./c09/README.md) | Continuity at a Point | `NAT` | `FOUNDATION` | p.16 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C10](./c10/README.md) | Jump Discontinuity | `MCQ` | `FOUNDATION` | p.16 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C11](./c11/README.md) | Continuous Functions on $[a, b]$ | `MSQ` | `STANDARD` | p.16 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C12](./c12/README.md) | Continuous but Not Differentiable | `MCQ` | `STANDARD` | p.16 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C13](./c13/README.md) | Non-Differentiability of $|x|$ | `MCQ` | `FOUNDATION` | p.17 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C14](./c14/README.md) | Piecewise Differentiability | `NAT` | `STANDARD` | p.17 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C15](./c15/README.md) | Product Rule | `NAT` | `STANDARD` | p.17 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C16](./c16/README.md) | Logarithmic Differentiation | `NAT` | `STANDARD` | p.17 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C17](./c17/README.md) | Inverse Function Derivative | `MCQ` | `STANDARD` | p.17 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C18](./c18/README.md) | Implicit Differentiation | `MCQ` | `STANDARD` | p.17 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C19](./c19/README.md) | Lagrange Mean Value Theorem | `NAT` | `FOUNDATION` | p.17 | [Card 18](../../Flashcards/maths/card-18/README.md) |
| [C20](./c20/README.md) | Rolle's Theorem Hypotheses | `MSQ` | `STANDARD` | p.17 | [Card 18](../../Flashcards/maths/card-18/README.md) |
| [C21](./c21/README.md) | Maclaurin Coefficient | `NAT` | `STANDARD` | p.18 | [Card 19](../../Flashcards/maths/card-19/README.md) |
| [C22](./c22/README.md) | Taylor Polynomial at $x = 1$ | `MCQ` | `FOUNDATION` | p.18 | [Card 19](../../Flashcards/maths/card-19/README.md) |
| [C23](./c23/README.md) | Maclaurin Series of $\cos(x)$ | `NAT` | `FOUNDATION` | p.18 | [Card 19](../../Flashcards/maths/card-19/README.md) |
| [C24](./c24/README.md) | Lagrange Remainder Bound | `MCQ` | `STANDARD` | p.18 | [Card 19](../../Flashcards/maths/card-19/README.md) |
| [C25](./c25/README.md) | Series Convergence of $\ln(1 + x)$ | `MSQ` | `STANDARD` | p.18 | [Card 19](../../Flashcards/maths/card-19/README.md) |
| [C26](./c26/README.md) | Limit via Taylor Expansion | `NAT` | `STANDARD` | p.18 | [Card 19](../../Flashcards/maths/card-19/README.md) |
| [C27](./c27/README.md) | Taylor Polynomial Estimate | `NAT` | `STANDARD` | p.18 | [Card 19](../../Flashcards/maths/card-19/README.md) |
| [C28](./c28/README.md) | Local Extrema Classification | `MCQ` | `STANDARD` | p.18 | [Card 20](../../Flashcards/maths/card-20/README.md) |
| [C29](./c29/README.md) | Higher-Order Derivative Test | `MSQ` | `STANDARD` | p.19 | [Card 20](../../Flashcards/maths/card-20/README.md) |
| [C30](./c30/README.md) | Global Maximum on Closed Interval | `NAT` | `STANDARD` | p.19 | [Card 20](../../Flashcards/maths/card-20/README.md) |
| [C31](./c31/README.md) | Open-Interval Extrema | `MCQ` | `STANDARD` | p.19 | [Card 20](../../Flashcards/maths/card-20/README.md) |
| [C32](./c32/README.md) | Inflection Point Trap | `MCQ` | `STANDARD` | p.19 | [Card 21](../../Flashcards/maths/card-21/README.md) |
| [C33](./c33/README.md) | 1D Optimization — Area | `NAT` | `FOUNDATION` | p.19 | [Card 20](../../Flashcards/maths/card-20/README.md) |
| [C34](./c34/README.md) | 1D Optimization — Open Box | `MCQ` | `STANDARD` | p.19 | [Card 20](../../Flashcards/maths/card-20/README.md) |
| [C35](./c35/README.md) | 1D Optimization — AM–GM | `NAT` | `STANDARD` | p.19 | [Card 21](../../Flashcards/maths/card-21/README.md) |
| [C36](./c36/README.md) | Concave Global Maximization | `NAT` | `STANDARD` | p.20 | [Card 21](../../Flashcards/maths/card-21/README.md) |
| [C37](./c37/README.md) | Quadratic Minimization | `NAT` | `STANDARD` | p.20 | [Card 21](../../Flashcards/maths/card-21/README.md) |
| [C38](./c38/README.md) | Convexity Theorems | `MSQ` | `STANDARD` | p.20 | [Card 21](../../Flashcards/maths/card-21/README.md) |
| [C39](./c39/README.md) | Differentiable with Discontinuous Derivative | `MSQ` | `CHALLENGE` | p.20 | [Card 17](../../Flashcards/maths/card-17/README.md) |
| [C40](./c40/README.md) | Double-Well Potential Minima | `MCQ` | `CHALLENGE` | p.20 | [Card 20](../../Flashcards/maths/card-20/README.md) |

---

Back to [Revision Banks Index](../README.md) • [Maths Flashcards](../../Flashcards/maths/README.md) • [Master Index](../../INDEX.md)
