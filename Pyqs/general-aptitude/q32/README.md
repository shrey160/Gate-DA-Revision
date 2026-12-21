# Q32: Calendar Reasoning (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part III — Analytical Aptitude: Syllogisms, Logic, Seating, Clocks & Calendars |
| **Question ID** | `Q32` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 13 — Clocks, Calendars & Seating / Direction Puzzles](../../../Flashcards/general-aptitude/card-13/README.md) |

## Question

If $1$ January $2027$ falls on a Friday, on what day of the week will $1$ January $2029$ fall?

- **A.** Sunday
- **B.** Monday
- **C.** Tuesday
- **D.** Wednesday

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B. Monday**

Count **odd days** (days mod $7$) across the two intervening full years:
1. **2027** is an ordinary year: $365 = 52 \times 7 + 1 \implies \mathbf{1\text{ odd day}}$ (1 Jan 2028 is Saturday).
2. **2028** is a leap year (divisible by $4$ and not a century year; includes 29 Feb 2028): $366 = 52 \times 7 + 2 \implies \mathbf{2\text{ odd days}}$ (1 Jan 2029 advances 2 days from Saturday).

Total odd days $= 1 + 2 = 3$:
$$\text{Friday} + 3\text{ days} = \mathbf{\text{Monday}}$$

Option check:
- **A. Sunday** — Incorrect (forgets that 2028 is a leap year; adds $1 + 1 = 2$ days).
- **B. Monday** — Correct.
- **C. Tuesday** — Incorrect (adds 4 days).
- **D. Wednesday** — Incorrect (adds 5 days).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always check whether **29 February** falls *inside* the interval between the two dates — crossing it adds $+2$ odd days instead of $+1$.
- **Concept Card:** [Card 13](../../../Flashcards/general-aptitude/card-13/README.md)
- **Navigation:** [← Previous](../q31/README.md) • [All GA PYQs](../README.md) • [Next →](../q33/README.md)
