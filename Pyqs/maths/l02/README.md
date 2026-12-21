# L02: Subspaces of Polynomials (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L02` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 09 — Vector Spaces, Basis & Rank-Nullity Theorem](../../../Flashcards/maths/card-09/README.md) |

## Question
Let $P_2$ be real polynomials of degree $\le 2$. Which sets are subspaces of $P_2$?

- **A.** $\{p : p(0) = 0\}$
- **B.** $\{p : p(0) = 1\}$
- **C.** $\{p : p'(0) = 0\}$
- **D.** $\{p : \deg(p) = 2\} \cup \{0\}$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

Recall that a nonempty subset $W \subseteq V$ is a subspace iff it contains the zero vector $\mathbf{0}$ and is closed under addition and scalar multiplication.

- **A is true:** The evaluation map $T_1(p) = p(0)$ is linear ($T_1(\alpha p + \beta q) = \alpha p(0) + \beta q(0)$). Hence $\{p : p(0) = 0\} = \ker(T_1)$ is a subspace (specifically $\operatorname{span}\{x, x^2\}$, dim 2).
- **B is false:** The zero polynomial $p(x) \equiv 0$ satisfies $p(0) = 0 \neq 1$, so the set does not contain the zero vector.
- **C is true:** The map $T_2(p) = p'(0)$ is linear ($T_2(\alpha p + \beta q) = \alpha p'(0) + \beta q'(0)$). Hence $\{p : p'(0) = 0\} = \ker(T_2)$ is a subspace (specifically $\operatorname{span}\{1, x^2\}$, dim 2).
- **D is false:** It is not closed under addition. For example, $p(x) = x^2$ and $q(x) = -x^2 + x$ both have degree 2, yet $p(x) + q(x) = x$ has degree 1, which is not in the set.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Any set defined as the kernel of a linear functional is a subspace; sets fixing a *nonzero* value or an *exact* degree fail subspace axioms.
- **Concept Card:** [Card 09](../../../Flashcards/maths/card-09/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l01/README.md) • [All Maths PYQs](../README.md) • [Next →](../l03/README.md)
