# Q46: Variable Elimination (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q46` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md) |

## Question
Binary chain $X \to Y \to Z$ has $P(x)=0.4$, $P(y \mid x)=0.7$, $P(y \mid \neg x)=0.2$, $P(z \mid y)=0.9$, $P(z \mid \neg y)=0.1$. What is $P(x \mid z)$? Give three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.629`

**Step 1 — Eliminate $Y$:** Join $P(Y \mid X)$ and $P(z \mid Y)$ and sum out $Y$ to obtain the factor $P(z \mid X)$:

$$\begin{aligned}
P(z \mid x) &= P(y \mid x) P(z \mid y) + P(\neg y \mid x) P(z \mid \neg y) \\
&= (0.7 \times 0.9) + (0.3 \times 0.1) = 0.63 + 0.03 = 0.66 \\
P(z \mid \neg x) &= P(y \mid \neg x) P(z \mid y) + P(\neg y \mid \neg x) P(z \mid \neg y) \\
&= (0.2 \times 0.9) + (0.8 \times 0.1) = 0.18 + 0.08 = 0.26
\end{aligned}$$

**Step 2 — Multiply by prior $P(X)$:**

$$\begin{aligned}
P(x, z) &= P(x) \cdot P(z \mid x) = 0.4 \times 0.66 = 0.264 \\
P(\neg x, z) &= P(\neg x) \cdot P(z \mid \neg x) = 0.6 \times 0.26 = 0.156
\end{aligned}$$

**Step 3 — Normalize:**

$$P(z) = 0.264 + 0.156 = 0.420$$

$$P(x \mid z) = \frac{0.264}{0.420} = \frac{22}{35} \approx 0.62857 \approx 0.629$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In a chain $X \to Y \to Z$, eliminating the middle node $Y$ gives the effective conditional table $P(z \mid X)$ directly, avoiding redundant recomputation.
- **Concept Card:** [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md)
- **Navigation:** [← Previous](../q45/README.md) • [All AI PYQs](../README.md) • [Next →](../q47/README.md)
