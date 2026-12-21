# L39: Four Fundamental Subspaces (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L39` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 15 |
| **Related Flashcard(s)** | [Card 09 — Vector Spaces, Basis & Rank-Nullity Theorem](../../../Flashcards/maths/card-09/README.md) |

## Question
$A$ is an $m \times n$ real matrix with rank $r$. Which statements ALWAYS hold?

- **A.** $\dim(\operatorname{null}(A)) = n - r$
- **B.** $\dim(\operatorname{null}(A^T)) = m - r$
- **C.** One-to-one $\iff r = n$
- **D.** Onto $\mathbb{R}^m \iff r = n$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C**

$A$ defines a linear map $T(\mathbf{x}) = A\mathbf{x}$ from domain $\mathbb{R}^n$ to codomain $\mathbb{R}^m$ with $\operatorname{rank}(A) = \operatorname{rank}(A^T) = r$.

- **A is true:** By Rank–Nullity applied to $A_{m \times n}$:
  $$\dim(\operatorname{null}(A)) = n - r$$
- **B is true:** By Rank–Nullity applied to $A^T_{n \times m}$:
  $$\dim(\operatorname{null}(A^T)) = m - r$$
- **C is true:** $T$ is **one-to-one (injective)** $\iff \operatorname{null}(A) = \{\mathbf{0}\} \iff \dim(\operatorname{null}(A)) = 0 \iff n - r = 0 \iff r = n$ (full column rank).
- **D is false:** $T$ is **onto (surjective)** $\mathbb{R}^m \iff C(A) = \mathbb{R}^m \iff r = m$ (full row rank), NOT $r = n$. For example, if $A$ is $3 \times 2$ of rank $2$, then $r = n = 2$, yet $A$ cannot map onto $\mathbb{R}^3$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For $A_{m \times n}$ of rank $r$: injective (one-to-one) $\iff r = n$ (full column rank), whereas surjective (onto $\mathbb{R}^m$) $\iff r = m$ (full row rank).
- **Concept Card:** [Card 09](../../../Flashcards/maths/card-09/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l38/README.md) • [All Maths PYQs](../README.md) • [Next →](../l40/README.md)
