# P16: Descriptive Statistics (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P16` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 04 — PMF, PDF, CDF, Expectation & Variance](../../../Flashcards/maths/card-04/README.md) |

## Question
For observations $2, 4, 4, 7, 8$, what is the population standard deviation?

- **A.** $\sqrt{4.8}$
- **B.** $\sqrt{6}$
- **C.** $\sqrt{19}$
- **D.** $4.8$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A ($\sqrt{4.8}$)**

1. **Population mean:**
   $$\mu = \frac{2 + 4 + 4 + 7 + 8}{5} = \frac{25}{5} = 5$$
2. **Squared deviations:**
   $$(2-5)^2 = 9, \quad (4-5)^2 = 1, \quad (4-5)^2 = 1, \quad (7-5)^2 = 4, \quad (8-5)^2 = 9$$
   $$\sum (x_i - \mu)^2 = 9 + 1 + 1 + 4 + 9 = 24$$
3. **Population variance & SD (divide by $N = 5$):**
   $$\sigma^2 = \frac{24}{5} = 4.8 \implies \sigma = \sqrt{4.8}$$

- **Why B is false:** $\sqrt{6} = \sqrt{24/4}$ is the *sample* SD (dividing by $n - 1 = 4$), not the population SD.
- **Why C is false:** $\sqrt{19}$ is incorrect.
- **Why D is false:** $4.8$ is the population *variance*, not the standard deviation.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Read carefully for *population* ($\div N$) vs *sample* ($\div (n-1)$) and *variance* vs *standard deviation*.
- **Concept Card:** [Card 04](../../../Flashcards/maths/card-04/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p15/README.md) • [All Maths PYQs](../README.md) • [Next →](../p17/README.md)
