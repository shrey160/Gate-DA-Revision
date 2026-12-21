# Q21: Number Theory (Cyclicity) (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part II — Quantitative Aptitude: Number Theory, Algebra, Probability & DI |
| **Question ID** | `Q21` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 06 — Powers, Exponents, Logarithms & Number Theory](../../../Flashcards/general-aptitude/card-06/README.md) |

## Question

What is the units digit of $7^{2027}$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3`

1. List the units digits of consecutive powers of $7$ to find the cycle length:
   - $7^1 \equiv \mathbf{7} \pmod{10}$
   - $7^2 = 49 \equiv \mathbf{9} \pmod{10}$
   - $7^3 = 343 \equiv \mathbf{3} \pmod{10}$
   - $7^4 = 2401 \equiv \mathbf{1} \pmod{10}$
   - $7^5 \equiv 7 \pmod{10}$ (cycle repeats every **4** powers: $7, 9, 3, 1$)
2. Reduce the exponent modulo $4$ (only the last two digits matter):
   $$2027 \equiv 27 = 4(6) + 3 \equiv 3 \pmod{4}$$
3. Match the remainder $3$ in the cycle:
   $$7^{2027} \equiv 7^3 = 343 \equiv \mathbf{3} \pmod{10}$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Digits $2, 3, 7, 8$ all have units-digit cyclicity $4$; check only the **last two digits** of the exponent mod $4$ (if remainder is $0$, use the 4th term in the cycle).
- **Concept Card:** [Card 06](../../../Flashcards/general-aptitude/card-06/README.md)
- **Navigation:** [← Previous](../q20/README.md) • [All GA PYQs](../README.md) • [Next →](../q22/README.md)
