# P34: Confidence Interval (Unknown $\sigma$) (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P34` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
An i.i.d. sample of size $16$ from a normal population has mean $5$ and sample SD $s = 2$. With $t_{0.975, 15} = 2.131$, what is the two-sided $95\%$ CI for $\mu$?

- **A.** $5 \pm 2.131 \cdot (2/4)$
- **B.** $5 \pm 1.96 \cdot (2/4)$
- **C.** $5 \pm 2.131 \cdot (2/16)$
- **D.** $5 \pm 2.131 \cdot (2/\sqrt{15})$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A ($5 \pm 2.131 \cdot (2/4)$)**

When population $\sigma$ is **unknown** and we estimate it with sample SD $s$, use the $t$-interval with $\text{df} = n - 1 = 15$ and $\text{SE} = s/\sqrt{n}$:
$$\bar{x} \pm t_{0.975,\, 15}\frac{s}{\sqrt{n}} = 5 \pm 2.131 \cdot \frac{2}{\sqrt{16}} = 5 \pm 2.131 \cdot \frac{2}{4}$$

- **Why B is false:** Uses $z_{0.975} = 1.96$ even though $\sigma$ is unknown.
- **Why C is false:** Divides by $n = 16$ instead of $\sqrt{n} = 4$.
- **Why D is false:** Divides by $\sqrt{n - 1} = \sqrt{15}$ instead of $\sqrt{n} = 4$ (the $n - 1$ is only for df and inside $s$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unknown $\sigma$ + normal sample $\implies$ $t_{n-1}$ critical value with standard error $s/\sqrt{n}$.
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p33/README.md) • [All Maths PYQs](../README.md) • [Next →](../p35/README.md)
