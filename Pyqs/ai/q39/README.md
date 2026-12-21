# Q39: Bayesian Networks (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q39` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 17 — Bayesian Networks](../../../Flashcards/ai/card-17/README.md), [Card 18 — Conditional Independence & d-Separation](../../../Flashcards/ai/card-18/README.md) |

## Question
$A$ and $B$ are independent fair binary variables and $C = A \lor B$ deterministically. What is $P(A = \text{true} \mid C = \text{true})$? Give three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.667`

List all 4 equally likely $(A, B)$ pairs (each with probability $1/4$):

| $A$ | $B$ | $C = A \lor B$ | Matches $C = \text{true}$? |
| :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | No (ruled out) |
| 0 | 1 | 1 | Yes |
| 1 | 0 | 1 | Yes |
| 1 | 1 | 1 | Yes |

Conditioning on $C = \text{true}$ leaves **3 equally likely** pairs: $(0, 1), (1, 0), (1, 1)$. Of these, **2** have $A = \text{true}$:

$$P(A = \text{true} \mid C = \text{true}) = \frac{2}{3} \approx 0.667$$

*(Explaining-away bonus: notice that if we also learn $B = \text{true}$, then $P(A = \text{true} \mid C = \text{true}, B = \text{true})$ drops back to $0.5$—demonstrating collider dependence!)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Conditioning on a deterministic OR collider eliminates `(0, 0)`, leaving 3 equally likely cases so the prior $0.5$ rises to $2/3 \approx 0.667$.
- **Concept Card:** [Card 18 — Conditional Independence & d-Separation](../../../Flashcards/ai/card-18/README.md)
- **Navigation:** [← Previous](../q38/README.md) • [All AI PYQs](../README.md) • [Next →](../q40/README.md)
