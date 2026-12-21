# P07: Bayes' Theorem (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P07` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 03 — Law of Total Probability & Bayes' Theorem](../../../Flashcards/maths/card-03/README.md) |

## Question
A disease affects $2\%$ of a population. A test has sensitivity $95\%$ and specificity $90\%$. Given a positive result, what is the probability the person has the disease? (Round to 3 decimals.)

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.162`

Let $D$ denote having the disease and $+$ denote a positive test result:
- $P(D) = 0.02 \implies P(D^c) = 0.98$
- Sensitivity: $P(+ \mid D) = 0.95$
- Specificity: $P(- \mid D^c) = 0.90 \implies P(+ \mid D^c) = 1 - 0.90 = 0.10$ (false positive rate)

By the Law of Total Probability:
$$P(+) = P(+ \mid D)P(D) + P(+ \mid D^c)P(D^c) = (0.95)(0.02) + (0.10)(0.98) = 0.019 + 0.098 = 0.117$$

By Bayes' Theorem:
$$P(D \mid +) = \frac{P(+ \mid D)P(D)}{P(+)} = \frac{0.019}{0.117} = 0.16239\ldots \approx 0.162$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Base-rate fallacy—even with high sensitivity ($95\%$) and specificity ($90\%$), a low prevalence ($2\%$) makes most positives false positives.
- **Concept Card:** [Card 03](../../../Flashcards/maths/card-03/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p06/README.md) • [All Maths PYQs](../README.md) • [Next →](../p08/README.md)
