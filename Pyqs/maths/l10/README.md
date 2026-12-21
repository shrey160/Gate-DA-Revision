# L10: Gaussian Elimination (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L10` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 11 — Systems of Linear Equations (Ax = b) & LU Decomposition](../../../Flashcards/maths/card-11/README.md) |

## Question
Solve $2x + y - z = 1$, $x - y + 2z = 4$, $3x + 2z = 5$. Find $x + y + z$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `-2/3` (approx. `-0.667`)

Label the equations:
- (1) $2x + y - z = 1$
- (2) $x - y + 2z = 4$
- (3) $3x + 2z = 5$

1. Add Eq. (1) and Eq. (2) to eliminate $y$:
   $$3x + z = 5 \quad \text{(4)}$$
2. Subtract Eq. (4) from Eq. (3):
   $$(3x + 2z) - (3x + z) = 5 - 5 \implies z = 0$$
3. Substitute $z = 0$ into Eq. (3):
   $$3x = 5 \implies x = \frac{5}{3}$$
4. Substitute $x = 5/3, z = 0$ into Eq. (2):
   $$\frac{5}{3} - y = 4 \implies y = \frac{5}{3} - \frac{12}{3} = -\frac{7}{3}$$
5. Compute the sum:
   $$x + y + z = \frac{5}{3} + \left(-\frac{7}{3}\right) + 0 = -\frac{2}{3}$$

**Verification:**
- Eq. (1): $2(5/3) + (-7/3) - 0 = 3/3 = 1$. ✓
- Eq. (2): $5/3 - (-7/3) + 0 = 12/3 = 4$. ✓
- Eq. (3): $3(5/3) + 0 = 5$. ✓

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always back-substitute into all original equations to verify arithmetic and sign accuracy before computing the requested combination.
- **Concept Card:** [Card 11](../../../Flashcards/maths/card-11/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l09/README.md) • [All Maths PYQs](../README.md) • [Next →](../l11/README.md)
