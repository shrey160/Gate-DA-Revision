# Q11: Permutations & Divisibility (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part II — Quantitative Aptitude: Number Theory, Algebra, Probability & DI |
| **Question ID** | `Q11` • GATE DA 2024 PYQ |
| **Type** | `NAT` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 10 — Elementary Statistics, Counting & Probability (GA Level)](../../../Flashcards/general-aptitude/card-10/README.md) • [Card 06 — Powers, Exponents, Logarithms & Number Theory](../../../Flashcards/general-aptitude/card-06/README.md) |

## Question

How many 4-digit positive integers divisible by $3$ can be formed using only the digits $\{1, 3, 4, 6, 7\}$, such that no digit appears more than once?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `48`

1. **Divisibility rule for 3:** An integer is divisible by $3$ if and only if the sum of its digits is divisible by $3$.
2. Compute the sum of all 5 available digits:
   $$1 + 3 + 4 + 6 + 7 = 21 \equiv 0 \pmod{3}$$
3. Forming a 4-digit number without repetition means **omitting exactly 1 digit** $d$ from the set. The remaining sum $21 - d$ is divisible by $3$ if and only if $d$ itself is divisible by $3$.
4. The multiples of $3$ in $\{1, 3, 4, 6, 7\}$ are **$3$** and **$6$** — giving **2 valid 4-digit subsets**:
   - $\{1, 4, 6, 7\}$ (sum $= 18$)
   - $\{1, 3, 4, 7\}$ (sum $= 15$)
5. Each subset has 4 distinct non-zero digits, so it can be arranged in $4! = 24$ ways.
6. Total valid 4-digit integers:
   $$2 \times 4! = 2 \times 24 = \mathbf{48}$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use the total digit sum minus the omitted digit to spot valid subsets immediately instead of testing all $\binom{5}{4} = 5$ combinations.
- **Concept Card:** [Card 10](../../../Flashcards/general-aptitude/card-10/README.md)
- **Navigation:** [← Previous](../q10/README.md) • [All GA PYQs](../README.md) • [Next →](../q12/README.md)
