# L13: Rank–Nullity Theorem (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L13` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 09 — Vector Spaces, Basis & Rank-Nullity Theorem](../../../Flashcards/maths/card-09/README.md) |

## Question
A linear map $T : \mathbb{R}^7 \to \mathbb{R}^4$ has rank $3$. What is $\dim(\operatorname{null}(T))$?

- **A.** $1$
- **B.** $3$
- **C.** $4$
- **D.** $7$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** ($4$)

By the **Rank–Nullity Theorem**, for any linear map $T : V \to W$ with finite-dimensional domain $V$:
$$\operatorname{rank}(T) + \operatorname{nullity}(T) = \dim(V)$$

Here the domain is $\mathbb{R}^7$, so $\dim(\text{domain}) = 7$ (the matrix representation of $T$ is $4 \times 7$):
$$3 + \dim(\operatorname{null}(T)) = 7 \implies \dim(\operatorname{null}(T)) = 7 - 3 = 4$$

**Why the other options are false:**
- **A** ($1$) mistakenly subtracts rank from the *codomain* dimension ($4 - 3 = 1$, which is actually $\dim(\operatorname{null}(A^T))$, the left nullspace).
- **B** ($3$) is the rank, not the nullity.
- **D** ($7$) is the dimension of the domain (only possible if $T = 0$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Rank + Nullity always equals the **domain** dimension $n$ (number of columns), never the codomain dimension $m$.
- **Concept Card:** [Card 09](../../../Flashcards/maths/card-09/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l12/README.md) • [All Maths PYQs](../README.md) • [Next →](../l14/README.md)
