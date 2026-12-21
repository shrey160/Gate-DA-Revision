# C24: Lagrange Remainder Bound (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C24` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 18 |
| **Related Flashcard(s)** | [Card 19 — Taylor & Maclaurin Series + Standard Expansions](../../../Flashcards/maths/card-19/README.md) |

## Question
Approximate $e^{0.1}$ with its 2nd-degree Maclaurin polynomial. Which upper bound on $|R_2|$ follows from Lagrange remainder using $\max(e^t)$ on $[0, 0.1]$?

- **A.** $e^{0.1} / 6$
- **B.** $e^{0.1} / 600$
- **C.** $e^{0.1} / 6000$
- **D.** $0$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** C — $e^{0.1} / 6000$

The Lagrange form of the remainder for the $n$-th degree Taylor polynomial centered at $a = 0$ is:
$$|R_n(x)| \le \frac{M |x|^{n+1}}{(n + 1)!}, \qquad M = \max_{t \in [0, x]} |f^{(n+1)}(t)|.$$

Here $f(t) = e^t$, $n = 2$, and $x = 0.1$:
- The $(n+1) = 3$rd derivative is $f^{(3)}(t) = e^t$.
- Since $e^t$ is increasing, $M = \max_{t \in [0, 0.1]} e^t = e^{0.1}$.
- $(n + 1)! = 3! = 6$.
- $|x|^{n+1} = (0.1)^3 = 0.001 = \dfrac{1}{1000}$.

Therefore:
$$|R_2(0.1)| \le \frac{e^{0.1} \cdot (0.1)^3}{3!} = \frac{e^{0.1} \cdot 0.001}{6} = \frac{e^{0.1}}{6000}.$$

**Why the other options are false:**
- **A** omits $(0.1)^3$.
- **B** uses $(0.1)^2 = 0.01$ instead of $(0.1)^3 = 0.001$.
- **D** would hold only if $e^t$ were a polynomial of degree $\le 2$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The Lagrange remainder for the *degree-$n$* polynomial uses the **$(n+1)$-th** derivative, **$(n+1)!$**, and **$|x - a|^{n+1}$** (not $n$).
- **Concept Card:** [Card 19](../../../Flashcards/maths/card-19/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c23/README.md) • [All Maths PYQs](../README.md) • [Next →](../c25/README.md)
