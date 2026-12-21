# Q35: Painted Cube Slicing (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part IV — Spatial Aptitude: Transformations, Folding, 3D Nets & Geometry |
| **Question ID** | `Q35` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 17 — 3D Cube Nets, Dice Opposite Faces & Painted-Cube Formulas](../../../Flashcards/general-aptitude/card-17/README.md) |

## Question

A solid $4 \times 4 \times 4$ cube is painted red on all six faces and then cut into $64$ unit cubes. How many unit cubes have **exactly two** painted faces?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `24`

Cubes with **exactly 2 painted faces** lie along the **12 edges**, excluding the 2 corners on each edge:

$$\text{2-face cubes} = 12(n - 2)$$

With $n = 4$:
$$12(4 - 2) = 12 \times 2 = \mathbf{24}$$

**Complete verification table ($n = 4$):**

| Painted Faces | Formula | Count ($n = 4$) |
| :---: | :---: | :---: |
| 3 faces (corners) | $8$ | $8$ |
| 2 faces (edges) | $12(n - 2)$ | $\mathbf{24}$ |
| 1 face (face interiors) | $6(n - 2)^2$ | $24$ |
| 0 faces (hidden core) | $(n - 2)^3$ | $8$ |
| **Total** | **$n^3$** | **$8 + 24 + 24 + 8 = 64$** |

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always verify your painted-cube counts sum to $n^3$ ($8 + 24 + 24 + 8 = 64$).
- **Concept Card:** [Card 17](../../../Flashcards/general-aptitude/card-17/README.md)
- **Navigation:** [← Previous](../q34/README.md) • [All GA PYQs](../README.md) • [Next →](../q36/README.md)
