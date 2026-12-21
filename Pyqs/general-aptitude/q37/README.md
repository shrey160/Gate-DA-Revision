# Q37: 3D Unfolding (Shortest Surface Path) (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part IV — Spatial Aptitude: Transformations, Folding, 3D Nets & Geometry |
| **Question ID** | `Q37` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 17 — 3D Cube Nets, Dice Opposite Faces & Painted-Cube Formulas](../../../Flashcards/general-aptitude/card-17/README.md) • [Card 18 — 2D/3D Assembling, Grouping & Gear / Projection Rules](../../../Flashcards/general-aptitude/card-18/README.md) |

## Question

An ant walks along the outside surface of a closed $3 \times 4 \times 5$ rectangular box from one corner to the diametrically opposite corner. What is the length of the shortest surface path?

- **A.** $\sqrt{74}$
- **B.** $\sqrt{80}$
- **C.** $\sqrt{90}$
- **D.** $12$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A. $\sqrt{74}$**

Unfold two adjacent faces flat into a single rectangle. A shortest surface path is a **straight-line diagonal** across that rectangle. For box dimensions $(a, b, c) = (3, 4, 5)$, there are three candidate paths:

1. $\sqrt{(3 + 4)^2 + 5^2} = \sqrt{49 + 25} = \mathbf{\sqrt{74}}$
2. $\sqrt{(3 + 5)^2 + 4^2} = \sqrt{64 + 16} = \sqrt{80}$
3. $\sqrt{(4 + 5)^2 + 3^2} = \sqrt{81 + 9} = \sqrt{90}$

*(General rule: expanding $(a+b)^2 + c^2 = a^2 + b^2 + c^2 + 2ab$ shows you minimize the cross term $2ab$ by **grouping the two smallest sides together**.)*

Option check:
- **A. $\sqrt{74}$** — Correct (minimum of the three unfolded diagonals).
- **B. $\sqrt{80}$** — Incorrect (non-optimal unfolding grouping $3$ and $5$).
- **C. $\sqrt{90}$** — Incorrect (worst unfolding grouping $4$ and $5$).
- **D. $12$** — Incorrect ($3 + 4 + 5$ is the Manhattan walk along edges, not the shortest surface path).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For a shortest corner-to-corner surface path on an $a \times b \times c$ cuboid ($a \le b \le c$), always compute $\sqrt{(a + b)^2 + c^2}$ (pair the two **smallest** dimensions).
- **Concept Card:** [Card 17](../../../Flashcards/general-aptitude/card-17/README.md)
- **Navigation:** [← Previous](../q36/README.md) • [All GA PYQs](../README.md) • [Next →](../q38/README.md)
