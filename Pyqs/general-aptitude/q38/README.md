# Q38: Regular Polygon Geometry (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part IV — Spatial Aptitude: Transformations, Folding, 3D Nets & Geometry |
| **Question ID** | `Q38` • GATE DA 2025 Style |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 08 — Mensuration, 2D/3D Geometry & Similarity Scaling](../../../Flashcards/general-aptitude/card-08/README.md) • [Card 18 — 2D/3D Assembling, Grouping & Gear / Projection Rules](../../../Flashcards/general-aptitude/card-18/README.md) |

## Question

A regular dodecagon ($12$-sided polygon) is inscribed in a circle of radius $r$. What is its total area?

- **A.** $2r^2$
- **B.** $3r^2$
- **C.** $3\sqrt{3}\,r^2$
- **D.** $6r^2$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B. $3r^2$**

Split the regular $n$-gon from the circle's center into $n$ congruent isosceles triangles, each with two legs of length $r$ and central angle $\frac{360^\circ}{n}$:

$$\text{Area} = \frac{n}{2} r^2 \sin\!\left(\frac{360^\circ}{n}\right)$$

For a dodecagon ($n = 12$):
- Central angle $= \frac{360^\circ}{12} = 30^\circ$
- $\sin(30^\circ) = \frac{1}{2}$

$$\text{Area} = 12 \times \frac{1}{2} r^2 \sin(30^\circ) = 6r^2 \times \frac{1}{2} = \mathbf{3r^2}$$

*(Sanity check: $3r^2 < \pi r^2 \approx 3.1416\,r^2$, strictly inside the circumscribed circle and very close to its area!)*

Option check:
- **A. $2r^2$** — Incorrect (this is the area of an inscribed **square**, $n = 4$).
- **B. $3r^2$** — Correct.
- **C. $3\sqrt{3}\,r^2$** — Incorrect (exceeds $\pi r^2 \approx 3.14\,r^2$, impossible for an inscribed polygon!).
- **D. $6r^2$** — Incorrect (forgets the $\sin(30^\circ) = \frac{1}{2}$ factor; also exceeds $\pi r^2$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Any polygon inscribed in a circle of radius $r$ must have area **strictly less than $\pi r^2 \approx 3.14\,r^2$** — that sanity check instantly eliminates C and D.
- **Concept Card:** [Card 08](../../../Flashcards/general-aptitude/card-08/README.md)
- **Navigation:** [← Previous](../q37/README.md) • [All GA PYQs](../README.md) • [Next →](../q39/README.md)
