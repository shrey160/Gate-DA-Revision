# Q35: Bayesian Networks (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q35` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 17 — Bayesian Networks: Factorization & Parameter Counting](../../../Flashcards/ai/card-17/README.md) |

## Question
Binary network $A \to B,\; A \to C$ uses arbitrary CPTs with no parameter tying. How many independent numeric parameters are required?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `5`

For a binary node with $k$ binary parents, its CPT has $2^k$ parent configurations (rows), and each row sums to `1`, so it requires $2^k \times (2 - 1) = 2^k$ independent parameters:

| Node | Parents | $k$ | Independent Parameters ($2^k$) |
| :---: | :---: | :---: | :---: |
| $A$ | $\emptyset$ | $0$ | $2^0 = 1$ ($P(a)$) |
| $B$ | $\{A\}$ | $1$ | $2^1 = 2$ ($P(b \mid a),\, P(b \mid \neg a)$) |
| $C$ | $\{A\}$ | $1$ | $2^1 = 2$ ($P(c \mid a),\, P(c \mid \neg a)$) |

$$\text{Total} = 1 + 2 + 2 = 5$$

*(Compare: A full unconstrained joint distribution over 3 binary variables requires $2^3 - 1 = 7$ parameters. The conditional independence $B \perp C \mid A$ saves 2 parameters.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Each binary variable with $k$ binary parents needs $2^k$ free CPT parameters—don't forget the complement constraint ($P(\neg x \mid \text{pa}) = 1 - P(x \mid \text{pa})$).
- **Concept Card:** [Card 17 — Bayesian Networks: Factorization & Parameter Counting](../../../Flashcards/ai/card-17/README.md)
- **Navigation:** [← Previous](../q34/README.md) • [All AI PYQs](../README.md) • [Next →](../q36/README.md)
