# P01: Counting: Committee Selection (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P01` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 01 — Counting Principles & Combinatorics](../../../Flashcards/maths/card-01/README.md) |

## Question
A committee of 3 is chosen from 5 statisticians and 4 programmers. How many committees contain at least one person from each group?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `70`

To have at least one person from each group in a committee of 3, the composition must be either:
1. **1 statistician and 2 programmers:**
   $$\binom{5}{1}\binom{4}{2} = 5 \times 6 = 30$$
2. **2 statisticians and 1 programmer:**
   $$\binom{5}{2}\binom{4}{1} = 10 \times 4 = 40$$

Summing the two mutually exclusive cases:
$$30 + 40 = 70$$

*(Alternative via complement: Total committees $\binom{9}{3} = 84$, minus all-statisticians $\binom{5}{3} = 10$, minus all-programmers $\binom{4}{3} = 4$: $84 - 10 - 4 = 70$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $\binom{9}{3} = 84$ overcounts by including single-group committees (all 3 statisticians or all 3 programmers).
- **Concept Card:** [Card 01](../../../Flashcards/maths/card-01/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [All Maths PYQs](../README.md) • [Next →](../p02/README.md)
