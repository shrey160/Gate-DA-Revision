# P36: One-Sample Z Test (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P36` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 08 — Hypothesis Testing ($Z$, $t$ & $\chi^2$ Tests)](../../../Flashcards/maths/card-08/README.md) |

## Question
Sample $n = 16$ from $\mathcal{N}(\mu, 4^2)$ has $\bar{x} = 52$. Test $H_0: \mu = 50$ vs $H_1: \mu > 50$ at $\alpha = 0.05$ (observed $z = 2$; right-tail critical $z_{0.95} = 1.645$). Decision?

- **A.** Reject $H_0$ because $2 > 1.645$.
- **B.** Do not reject $H_0$ because $2 < 1.96$.
- **C.** Reject $H_0$ only for a two-sided test.
- **D.** Invalid because $n = 16$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A (Reject $H_0$ because $2 > 1.645$.)**

Check the test statistic:
$$z = \frac{\bar{x} - \mu_0}{\sigma / \sqrt{n}} = \frac{52 - 50}{4 / \sqrt{16}} = \frac{2}{1} = 2$$

Because $H_1: \mu > 50$ is a **one-sided right-tailed** test at $\alpha = 0.05$, the entire $0.05$ rejection probability lies in the upper tail, giving critical value $z_{0.95} = 1.645$. Since $2 > 1.645$, we **reject $H_0$**.

- **Why B is false:** $1.96 = z_{0.975}$ is the *two-sided* critical value at $\alpha = 0.05$ (and even then, $2 > 1.96$, so the inequality $2 < 1.96$ is also false!).
- **Why C is false:** It is rejected for both this one-sided test and a two-sided test ($2 > 1.96$).
- **Why D is false:** Small $n$ is completely valid for a $z$-test when the population is **normal** and $\sigma$ is **known**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Match the critical value to the alternative hypothesis: one-sided $\alpha = 0.05 \implies 1.645$; two-sided $\alpha = 0.05 \implies 1.96$.
- **Concept Card:** [Card 08](../../../Flashcards/maths/card-08/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p35/README.md) • [All Maths PYQs](../README.md) • [Next →](../p37/README.md)
