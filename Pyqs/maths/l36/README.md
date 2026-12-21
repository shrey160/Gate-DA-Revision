# L36: Nullity from Singular Values (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L36` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 14 |
| **Related Flashcard(s)** | [Card 15 — Singular Value Decomposition (SVD)](../../../Flashcards/maths/card-15/README.md) |

## Question
$A$ is a real $3 \times 2$ matrix with singular values $5$ and $0$. Find $\dim(\operatorname{null}(A))$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1`

1. The **rank** of any matrix equals the number of **strictly positive (nonzero) singular values**:
   $$\text{Singular values} = \{5, 0\} \implies \operatorname{rank}(A) = 1$$
2. Since $A$ is $3 \times 2$, its domain is $\mathbb{R}^2$ ($n = 2$ columns).
3. Apply the **Rank–Nullity Theorem**:
   $$\dim(\operatorname{null}(A)) = n - \operatorname{rank}(A) = 2 - 1 = 1$$

*(Note: $\dim(\operatorname{null}(A^T)) = m - r = 3 - 1 = 2$ is the left nullspace dimension.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $\operatorname{rank}(A) = \#\{\sigma_i > 0\}$, and $\operatorname{nullity}(A) = n - \operatorname{rank}(A)$ where $n$ is the number of columns.
- **Concept Card:** [Card 15](../../../Flashcards/maths/card-15/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l35/README.md) • [All Maths PYQs](../README.md) • [Next →](../l37/README.md)
