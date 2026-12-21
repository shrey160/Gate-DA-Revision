# Q47: Variable Elimination (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q47` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md) |

## Question
Binary $H$ has four binary children $L_1, L_2, L_3, L_4$. Query $L_1$ with no evidence. If $H$ is eliminated first, how many entries are in the dense joined product factor before summing $H$ out?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `32`

The initial CPT factors are:
$$P(H),\quad P(L_1 \mid H),\quad P(L_2 \mid H),\quad P(L_3 \mid H),\quad P(L_4 \mid H)$$

Every single one of these five factors mentions $H$. Therefore, eliminating $H$ **first** forces us to join **all five** factors into one dense product factor with scope:

$$(H, L_1, L_2, L_3, L_4)$$

Because all five variables are binary, the size of this joined factor **before** summing $H$ out is:

$$2^5 = 32 \text{ entries}$$

*(After summing $H$ out, the remaining factor has scope $(L_1, L_2, L_3, L_4)$ with $2^4 = 16$ entries. By contrast, eliminating the barren leaves $L_2, L_3, L_4$ first keeps every factor at size at most $2^2 = 4$!)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A bad elimination order (eliminating a high-degree hub like $H$ first) causes exponential factor blow-up ($2^5 = 32$ entries instead of $2^2 = 4$).
- **Concept Card:** [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md)
- **Navigation:** [← Previous](../q46/README.md) • [All AI PYQs](../README.md) • [Next →](../q48/README.md)
