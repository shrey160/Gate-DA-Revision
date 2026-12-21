# Q31: Clock Angles (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part III — Analytical Aptitude: Syllogisms, Logic, Seating, Clocks & Calendars |
| **Question ID** | `Q31` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 13 — Clocks, Calendars & Seating / Direction Puzzles](../../../Flashcards/general-aptitude/card-13/README.md) |

## Question

What is the acute/reflex smaller angle (in degrees) between the hour and minute hands of a clock at $3{:}40$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `130`

Use the standard clock-angle formula for time $H{:}M$:

$$\theta = |30H - 5.5M|$$

Substitute $H = 3$, $M = 40$:
$$\theta = |30(3) - 5.5(40)| = |90 - 220| = |-130| = \mathbf{130^\circ}$$

Since $130^\circ \le 180^\circ$, it is already the smaller angle (the reflex angle is $360^\circ - 130^\circ = 230^\circ$).

*(Sanity check: minute hand at $40 \times 6^\circ = 240^\circ$; hour hand at $3 \times 30^\circ + 40 \times 0.5^\circ = 110^\circ$; difference $= 240^\circ - 110^\circ = 130^\circ$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use $\theta = |30H - 5.5M|$ and take $\min(\theta, 360^\circ - \theta)$ for the smaller angle — never forget the hour hand's $+0.5^\circ/\text{min}$ drift.
- **Concept Card:** [Card 13](../../../Flashcards/general-aptitude/card-13/README.md)
- **Navigation:** [← Previous](../q30/README.md) • [All GA PYQs](../README.md) • [Next →](../q32/README.md)
