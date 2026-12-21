# Q27: Monotonicity Reasoning (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part III — Analytical Aptitude: Syllogisms, Logic, Seating, Clocks & Calendars |
| **Question ID** | `Q27` • GATE DA 2025 Style |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 11 — Deductive Logic, Syllogisms & Contrapositive Rules](../../../Flashcards/general-aptitude/card-11/README.md) |

## Question

Weight $w(a)$ as a function of age $a$ is identical for two brothers (ages $a_1 < a_2$), strictly increasing up to age $50$ and strictly decreasing after age $50$. On a day when both have the exact same weight, which must be true?

- **A.** $a_1 < a_2 < 50$
- **B.** $a_1 < 50 < a_2$
- **C.** $50 < a_1 < a_2$
- **D.** $a_1 + a_2 = 100$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B. $a_1 < 50 < a_2$**

A **strictly monotonic** function is **one-to-one (injective)** on that interval:
- For $a \le 50$, $w(a)$ is strictly increasing $\implies$ if $a_1 < a_2 \le 50$, then $w(a_1) < w(a_2)$ (cannot be equal).
- For $a \ge 50$, $w(a)$ is strictly decreasing $\implies$ if $50 \le a_1 < a_2$, then $w(a_1) > w(a_2)$ (cannot be equal).

Therefore, for two distinct ages $a_1 < a_2$ to satisfy $w(a_1) = w(a_2)$, they **must lie on opposite sides of the peak age $50$**: $a_1 < 50 < a_2$.

Option check:
- **A.** Incorrect — Strictly increasing implies $w(a_1) < w(a_2)$.
- **B.** Correct.
- **C.** Incorrect — Strictly decreasing implies $w(a_1) > w(a_2)$.
- **D.** Incorrect — Symmetry about $a = 50$ is *not* stated; e.g., $w$ could rise slowly and drop steeply.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A unimodal function with a strict peak at $x_0$ can only take equal values at distinct inputs straddling $x_0$; never assume symmetry ($a_1 + a_2 = 2x_0$) unless explicitly stated.
- **Concept Card:** [Card 11](../../../Flashcards/general-aptitude/card-11/README.md)
- **Navigation:** [← Previous](../q26/README.md) • [All GA PYQs](../README.md) • [Next →](../q28/README.md)
