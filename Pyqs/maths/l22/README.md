# L22: Pseudoinverse Spectral Norm (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L22` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 15 — Singular Value Decomposition (SVD)](../../../Flashcards/maths/card-15/README.md) |

## Question
A real $4 \times 3$ matrix $A$ has rank $2$ and nonzero singular values $5$ and $1$. What is $\|A^+\|_2$ (Moore–Penrose pseudoinverse)?

- **A.** $1/5$
- **B.** $1$
- **C.** $5$
- **D.** Undefined (rectangular)

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** ($1$)

If $A = U\Sigma V^T$ is the SVD of $A$ with nonzero singular values $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_r > 0$, then its Moore–Penrose pseudoinverse is:
$$A^+ = V\Sigma^+ U^T$$
where $\Sigma^+$ is obtained by transposing $\Sigma$ and taking the **reciprocal of every nonzero singular value** (leaving zeros as zeros).

1. The nonzero singular values of $A$ are $5$ and $1$.
2. Therefore, the nonzero singular values of $A^+$ are $\frac{1}{5}$ and $\frac{1}{1} = 1$ (plus one zero singular value).
3. The spectral norm ($2$-norm) of any matrix is its **largest** singular value:
   $$\|A^+\|_2 = \max\!\left(\frac{1}{5},\; 1\right) = \frac{1}{\sigma_{\min > 0}(A)} = \frac{1}{1} = 1$$

**Why the other options are false:**
- **A** ($1/5$) is the *smallest nonzero* singular value of $A^+$, i.e., $1/\sigma_{\max}(A)$, not the largest.
- **C** ($5$) is $\|A\|_2 = \sigma_1(A)$, not $\|A^+\|_2$.
- **D** is false: the Moore–Penrose pseudoinverse $A^+$ exists and is unique for **every** real or complex matrix, including rectangular and rank-deficient ones.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The spectral norm of the pseudoinverse is $\|A^+\|_2 = \frac{1}{\sigma_{\min > 0}(A)}$, taking the reciprocal of the *smallest nonzero* singular value.
- **Concept Card:** [Card 15](../../../Flashcards/maths/card-15/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l21/README.md) • [All Maths PYQs](../README.md) • [Next →](../l23/README.md)
