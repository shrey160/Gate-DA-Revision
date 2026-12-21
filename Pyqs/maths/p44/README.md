# P44: Confidence Interval Interpretation (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P44` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
An exact two-sided $95\%$ $z$-CI for $\mu$ is computed from an i.i.d. normal sample (known $\sigma > 0$). Which statements are correct?

- **A.** Procedure covers fixed true $\mu$ in $95\%$ of repeated samples.
- **B.** Frequentist prob is $0.95$ that fixed $\mu$ lies in this observed interval.
- **C.** Raising confidence to $99\%$ widens the interval.
- **D.** Quadrupling $n$ halves the interval width.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

- **A (True):** That is the exact frequentist definition of a $95\%$ confidence interval: over repeated independent samples, $95\%$ of the constructed random intervals capture the fixed true parameter $\mu$.
- **B (False):** In frequentist statistics, $\mu$ is a fixed (non-random) constant and the observed interval $[l, u]$ is already realized — so $\mu$ either lies inside it (probability $1$) or does not (probability $0$).
- **C (True):** Raising confidence from $95\%$ to $99\%$ increases $z_{\alpha/2}$ from $1.96$ to $2.576$, increasing the width $2z_{\alpha/2}\sigma/\sqrt{n}$.
- **D (True):** Width $W = \dfrac{2z_{\alpha/2}\sigma}{\sqrt{n}}$. Replacing $n$ with $4n$ gives $\dfrac{2z_{\alpha/2}\sigma}{\sqrt{4n}} = \dfrac{W}{2}$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Confidence describes the *procedure* across repeated samples, not a probability about a fixed $\mu$ in a single realized interval.
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p43/README.md) • [All Maths PYQs](../README.md) • [Next →](../p45/README.md)
