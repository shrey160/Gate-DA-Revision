# Q20: Logarithms (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part II — Quantitative Aptitude: Number Theory, Algebra, Probability & DI |
| **Question ID** | `Q20` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 06 — Powers, Exponents, Logarithms & Number Theory](../../../Flashcards/general-aptitude/card-06/README.md) |

## Question

Solve for $x > 0$:

$$\log_2(x) + \log_4(x) + \log_{16}(x) = \frac{21}{4}$$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `8`

1. Use the base-power identity $\log_{b^k}(x) = \frac{1}{k}\log_b(x)$ to convert all terms to base $2$:
   - $\log_4(x) = \log_{2^2}(x) = \frac{1}{2}\log_2(x)$
   - $\log_{16}(x) = \log_{2^4}(x) = \frac{1}{4}\log_2(x)$
2. Substitute and combine coefficients:
   $$\left(1 + \frac{1}{2} + \frac{1}{4}\right)\log_2(x) = \frac{7}{4}\log_2(x) = \frac{21}{4}$$
3. Solve for $\log_2(x)$ and then $x$:
   $$\log_2(x) = \frac{21}{7} = 3 \implies x = 2^3 = \mathbf{8}$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Convert logs with related bases ($2, 4, 16$) immediately using $\log_{2^k}(x) = \frac{1}{k}\log_2(x)$ — and remember to exponentiate back to get $x = 2^3 = 8$, not $3$.
- **Concept Card:** [Card 06](../../../Flashcards/general-aptitude/card-06/README.md)
- **Navigation:** [← Previous](../q19/README.md) • [All GA PYQs](../README.md) • [Next →](../q21/README.md)
