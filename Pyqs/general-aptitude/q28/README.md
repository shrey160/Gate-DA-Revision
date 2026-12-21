# Q28: Number Series (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part III — Analytical Aptitude: Syllogisms, Logic, Seating, Clocks & Calendars |
| **Question ID** | `Q28` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 12 — Analogies, Inductive Patterns & Coding–Decoding](../../../Flashcards/general-aptitude/card-12/README.md) • [Card 07 — Series (AP / GP), Speed–Distance & Time–Work](../../../Flashcards/general-aptitude/card-07/README.md) |

## Question

Find the missing term in the series:

$$3,\ 8,\ 18,\ 38,\ 78,\ \underline{\quad}$$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `158`

**Method 1 (First Differences — fastest):**
- $8 - 3 = +5$
- $18 - 8 = +10$
- $38 - 18 = +20$
- $78 - 38 = +40$

The differences double each step ($+5, +10, +20, +40, \mathbf{+80}$):
$$78 + 80 = \mathbf{158}$$

**Method 2 (Recurrence Relation):**
$$a_{n+1} = 2a_n + 2 \implies a_6 = 2(78) + 2 = 156 + 2 = \mathbf{158}$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always compute first differences first — a geometric pattern in differences ($5, 10, 20, 40, \ldots$) immediately reveals the next term.
- **Concept Card:** [Card 12](../../../Flashcards/general-aptitude/card-12/README.md)
- **Navigation:** [← Previous](../q27/README.md) • [All GA PYQs](../README.md) • [Next →](../q29/README.md)
