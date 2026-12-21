# Q42: Variable Elimination (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q42` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md) |

## Question
$f(0,0)=0.3$, $f(0,1)=0.7$, $f(1,0)=0.6$, $f(1,1)=0.4$ for scope $(A, B)$, and $g(B=0)=0.2$, $g(B=1)=0.8$. What is $\sum_B f(A=1, B) \cdot g(B)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.44`

Fix $A = 1$ and perform the pointwise product followed by summing over $B \in \{0, 1\}$:

$$\sum_{b \in \{0, 1\}} f(A=1, B=b) \cdot g(B=b) = f(1, 0) \cdot g(0) + f(1, 1) \cdot g(1)$$

$$= (0.6 \times 0.2) + (0.4 \times 0.8) = 0.12 + 0.32 = 0.44$$

*(Check for $A=0$ as well, which connects directly to [Q43](../q43/README.md): $0.3 \times 0.2 + 0.7 \times 0.8 = 0.06 + 0.56 = 0.62$!)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Match values strictly by shared variable assignment ($B=0$ with $B=0$, $B=1$ with $B=1$) when computing the pointwise product and sum-out.
- **Concept Card:** [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md)
- **Navigation:** [← Previous](../q41/README.md) • [All AI PYQs](../README.md) • [Next →](../q43/README.md)
