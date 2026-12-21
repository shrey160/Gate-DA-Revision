# L30: Eigenvalues of $A^T A$ from SVD (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L30` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 13 |
| **Related Flashcard(s)** | [Card 15 — Singular Value Decomposition (SVD)](../../../Flashcards/maths/card-15/README.md) |

## Question
$A$ is a real $2 \times 3$ matrix of rank $2$ with nonzero singular values $3$ and $2$. What are the eigenvalues of $A^T A$ (with multiplicities)?

- **A.** $9, 4, 0$
- **B.** $3, 2, 0$
- **C.** $9, 4$
- **D.** $3, 2, 1$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** ($9, 4, 0$)

1. Check the dimensions of $A^T A$:
   - $A$ is $2 \times 3 \implies A^T$ is $3 \times 2$.
   - Therefore $A^T A$ is a **$3 \times 3$** symmetric PSD matrix, so it has **3** eigenvalues (counted with multiplicity).
2. By the SVD relation $A^T A = V(\Sigma^T \Sigma)V^T$, the nonzero eigenvalues of $A^T A$ are the **squares** of the nonzero singular values of $A$:
   $$\lambda_1 = \sigma_1^2 = 3^2 = 9, \qquad \lambda_2 = \sigma_2^2 = 2^2 = 4$$
3. Since $\operatorname{rank}(A^T A) = \operatorname{rank}(A) = 2$, the remaining $3 - 2 = 1$ eigenvalue is $0$.
4. Thus the eigenvalues of $A^T A$ are **$9, 4, 0$**.

**Why the other options are false:**
- **B** ($3, 2, 0$) forgets to square the singular values.
- **C** ($9, 4$) gives the eigenvalues of $AA^T$ ($2 \times 2$), not $A^T A$ ($3 \times 3$).
- **D** ($3, 2, 1$) neither squares the singular values nor includes the required zero eigenvalue.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $A^T A$ ($n \times n$) and $AA^T$ ($m \times m$) share the same nonzero eigenvalues $\sigma_i^2$, differing only in how many zero eigenvalues pad them out to $n$ vs. $m$.
- **Concept Card:** [Card 15](../../../Flashcards/maths/card-15/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l29/README.md) • [All Maths PYQs](../README.md) • [Next →](../l31/README.md)
