# L04: Coordinates in a Basis (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L04` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 09 — Vector Spaces, Basis & Rank-Nullity Theorem](../../../Flashcards/maths/card-09/README.md) |

## Question
In $\mathbb{R}^3$, let $\mathbf{v}_1 = (1, 1, 0)$, $\mathbf{v}_2 = (1, 0, 1)$, $\mathbf{v}_3 = (0, 1, 1)$. What are the coordinates of $\mathbf{x} = (2, 1, 3)$ in ordered basis $(\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3)$?

- **A.** $(0, 2, 1)$
- **B.** $(2, 0, 1)$
- **C.** $(1, 1, 1)$
- **D.** $(1, 2, 0)$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** ($(0, 2, 1)$)

We need $(c_1, c_2, c_3)$ such that $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + c_3\mathbf{v}_3 = \mathbf{x}$:
$$\begin{bmatrix} 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix} \begin{bmatrix} c_1 \\ c_2 \\ c_3 \end{bmatrix} = \begin{bmatrix} 2 \\ 1 \\ 3 \end{bmatrix}$$

This gives the linear system:
1. $c_1 + c_2 = 2$
2. $c_1 + c_3 = 1$
3. $c_2 + c_3 = 3$

Add Eq. (1) and Eq. (2), then subtract Eq. (3):
$$(c_1 + c_2) + (c_1 + c_3) - (c_2 + c_3) = 2 + 1 - 3 \implies 2c_1 = 0 \implies c_1 = 0$$

Substitute $c_1 = 0$ back into Eq. (1) and Eq. (2):
- $c_2 = 2 - 0 = 2$
- $c_3 = 1 - 0 = 1$

Check in Eq. (3): $c_2 + c_3 = 2 + 1 = 3$. Verified!

**Why the other options are false:**
- **B** $(2, 0, 1)$: $2(1,1,0) + 0 + 1(0,1,1) = (2, 3, 1) \neq (2, 1, 3)$.
- **C** $(1, 1, 1)$: gives $(2, 2, 2) \neq (2, 1, 3)$.
- **D** $(1, 2, 0)$: gives $(3, 1, 2) \neq (2, 1, 3)$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Coordinates $[x]_\mathcal{B}$ are the unique scalars solving $B\mathbf{c} = \mathbf{x}$ where columns of $B$ are the ordered basis vectors.
- **Concept Card:** [Card 09](../../../Flashcards/maths/card-09/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l03/README.md) • [All Maths PYQs](../README.md) • [Next →](../l05/README.md)
