# Engineering Mathematics (`maths`) — Revision Checkpoints (Q1–Q16)

All **16 embedded amber checkpoint cards** from `GATE_DA_Maths_Flashcards.pdf`. Solve each problem on paper before revealing the answer.

- **Back to Deck:** [Maths Flashcards Index](../README.md)
- **Cheatsheet:** [Pyqs/maths/cheatsheet.md](../../../Pyqs/maths/cheatsheet.md)
- **Revision Bank:** [Pyqs/maths/README.md](../../../Pyqs/maths/README.md)

| Checkpoint | Module | Topic | Type | Related Card(s) |
| :---: | :---: | :--- | :---: | :--- |
| [Q1](#checkpoint-q1) | M1 | Combinatorics & Independence | NAT | [Card 01](../card-01/README.md), [Card 02](../card-02/README.md) |
| [Q2](#checkpoint-q2) | M1 | Bayes' Theorem | NAT | [Card 03](../card-03/README.md) |
| [Q3](#checkpoint-q3) | M2 | Continuous PDF, Mean & Variance | NAT | [Card 04](../card-04/README.md) |
| [Q4](#checkpoint-q4) | M2 | Uncorrelated vs Independent | Conceptual | [Card 05](../card-05/README.md) |
| [Q5](#checkpoint-q5) | M3 | Exponential & Linear Combination of Normals | NAT | [Card 06](../card-06/README.md), [Card 05](../card-05/README.md) |
| [Q6](#checkpoint-q6) | M3 | CLT Confidence Interval & $\chi^2$ Degrees of Freedom | NAT | [Card 07](../card-07/README.md), [Card 08](../card-08/README.md) |
| [Q7](#checkpoint-q7) | M4 | Rank-Nullity & Linear Systems | Conceptual/NAT | [Card 09](../card-09/README.md), [Card 11](../card-11/README.md) |
| [Q8](#checkpoint-q8) | M4 | Determinant Scaling & Idempotent Matrix | NAT | [Card 10](../card-10/README.md) |
| [Q9](#checkpoint-q9) | M5 | Eigenvalues & Cayley–Hamilton | NAT/Algebraic | [Card 13](../card-13/README.md) |
| [Q10](#checkpoint-q10) | M5 | Projection & SVD Norms | NAT | [Card 12](../card-12/README.md), [Card 15](../card-15/README.md) |
| [Q11](#checkpoint-q11) | M6 | Limits & Indeterminate Forms | NAT | [Card 16](../card-16/README.md) |
| [Q12](#checkpoint-q12) | M6 | Continuity & Leibniz Rule | NAT/Derivative | [Card 17](../card-17/README.md) |
| [Q13](#checkpoint-q13) | M7 | MVT & Maclaurin Coefficient | NAT | [Card 18](../card-18/README.md), [Card 19](../card-19/README.md) |
| [Q14](#checkpoint-q14) | M8 | Global Extrema on Closed Interval | NAT | [Card 20](../card-20/README.md) |
| [Q15](#checkpoint-q15) | M8 | Higher-Order Derivative Test | Conceptual | [Card 20](../card-20/README.md) |
| [Q16](#checkpoint-q16) | M8 | Convexity & Jensen's Inequality | Conceptual/NAT | [Card 21](../card-21/README.md) |

---

## Module 1 — Counting, Probability Axioms & Bayes' Theorem

### Checkpoint Q1
**Topic:** Combinatorics & Independence (NAT) • **Source:** Page 2 • **Cards:** [Card 01](../card-01/README.md), [Card 02](../card-02/README.md)

**(i)** How many non-negative integer solutions exist to $x_1 + x_2 + x_3 = 10$?
**(ii)** Given $P(A) = 0.4$, $P(B) = 0.5$, find $P(A \cup B)$ if $A, B$ are **(a)** mutually exclusive and **(b)** independent.

<details>
<summary>Reveal Answer</summary>

**(i)** By stars-and-bars for non-negative integer solutions ($n = 10$, $k = 3$):
$$C(n + k - 1, k - 1) = C(10 + 3 - 1, 3 - 1) = C(12, 2) = \frac{12 \times 11}{2} = \mathbf{66}.$$

**(ii)**
- **(a) Mutually exclusive** ($P(A \cap B) = 0$):
  $$P(A \cup B) = P(A) + P(B) = 0.4 + 0.5 = \mathbf{0.9}.$$
- **(b) Independent** ($P(A \cap B) = P(A)P(B)$):
  $$P(A \cup B) = 0.4 + 0.5 - (0.4)(0.5) = 0.9 - 0.2 = \mathbf{0.7}.$$

</details>

---

### Checkpoint Q2
**Topic:** Bayes' Theorem (NAT) • **Source:** Page 3 • **Card:** [Card 03](../card-03/README.md)

A disease has prevalence $1\%$ ($P(D) = 0.01$). A test has sensitivity $P(+ \mid D) = 0.99$ and false-positive rate $P(+ \mid D^c) = 0.05$. If a person tests positive, what is $P(D \mid +)$?

<details>
<summary>Reveal Answer</summary>

By Bayes' Theorem and the Law of Total Probability:
$$P(D \mid +) = \frac{P(+ \mid D)\,P(D)}{P(+ \mid D)\,P(D) + P(+ \mid D^c)\,P(D^c)} = \frac{0.99 \times 0.01}{0.99 \times 0.01 + 0.05 \times 0.99} = \frac{0.0099}{0.0594} = \mathbf{\frac{1}{6}} \approx \mathbf{0.1667}.$$

*(Note how the factor $0.99$ cancels cleanly from numerator and denominator: $\frac{0.01}{0.01 + 0.05} = \frac{1}{6}$. Classic base-rate fallacy!)*

</details>

---

## Module 2 — Random Variables, Expectation, Variance & Joint Distributions

### Checkpoint Q3
**Topic:** Continuous PDF, Mean & Variance (NAT) • **Source:** Page 3 • **Card:** [Card 04](../card-04/README.md)

A continuous RV $X$ has PDF $f(x) = c x^2$ for $0 \le x \le 2$ (and $0$ elsewhere). Find $c$, $E[X]$, and $\operatorname{Var}(X)$.

<details>
<summary>Reveal Answer</summary>

1. **Normalization constant $c$:**
   $$\int_0^2 c x^2\,dx = c\left[\frac{x^3}{3}\right]_0^2 = \frac{8c}{3} = 1 \implies c = \mathbf{\frac{3}{8}}.$$
2. **Mean $E[X]$:**
   $$E[X] = \frac{3}{8}\int_0^2 x^3\,dx = \frac{3}{8}\left[\frac{x^4}{4}\right]_0^2 = \frac{3}{8}(4) = \mathbf{1.5}.$$
3. **Second moment $E[X^2]$:**
   $$E[X^2] = \frac{3}{8}\int_0^2 x^4\,dx = \frac{3}{8}\left[\frac{x^5}{5}\right]_0^2 = \frac{3}{8}\left(\frac{32}{5}\right) = \frac{12}{5} = \mathbf{2.4}.$$
4. **Variance $\operatorname{Var}(X)$:**
   $$\operatorname{Var}(X) = E[X^2] - (E[X])^2 = 2.4 - 1.5^2 = 2.4 - 2.25 = \mathbf{0.15}.$$

</details>

---

### Checkpoint Q4
**Topic:** Uncorrelated vs Independent • **Source:** Page 4 • **Card:** [Card 05](../card-05/README.md)

Let $X$ be uniform on $\{-1, 0, 1\}$ and $Y = X^2$. Compute $\operatorname{Cov}(X, Y)$ and state whether $X$ and $Y$ are independent.

<details>
<summary>Reveal Answer</summary>

- **Covariance:**
  $$E[X] = \frac{-1 + 0 + 1}{3} = 0, \qquad E[XY] = E[X^3] = \frac{(-1)^3 + 0^3 + 1^3}{3} = \frac{-1 + 0 + 1}{3} = 0.$$
  $$\operatorname{Cov}(X, Y) = E[XY] - E[X]E[Y] = 0 - 0 \cdot E[Y] = \mathbf{0}.$$
- **Independence:** They are **NOT independent**, because:
  $$P(Y = 0 \mid X = 0) = 1 \neq P(Y = 0) = \frac{1}{3}.$$
  *(Zero covariance only measures lack of **linear** relationship.)*

</details>

---

## Module 3 — Standard Distributions, CLT & Hypothesis Testing

### Checkpoint Q5
**Topic:** Exponential & Linear Combination of Normals • **Source:** Page 5 • **Cards:** [Card 06](../card-06/README.md), [Card 05](../card-05/README.md)

**(i)** $X \sim \operatorname{Exp}(\lambda = 0.5)$: find $E[X]$, $\operatorname{Var}(X)$, and $P(X > 5 \mid X > 3)$.
**(ii)** Independent $X \sim \mathcal{N}(10, 4)$ and $Y \sim \mathcal{N}(5, 9)$: find mean and SD of $2X - Y$.

<details>
<summary>Reveal Answer</summary>

**(i)** For $\operatorname{Exp}(\lambda = 0.5)$:
- $E[X] = \dfrac{1}{\lambda} = \dfrac{1}{0.5} = \mathbf{2}$.
- $\operatorname{Var}(X) = \dfrac{1}{\lambda^2} = \dfrac{1}{0.25} = \mathbf{4}$.
- By memorylessness:
  $$P(X > 5 \mid X > 3) = P(X > 2) = e^{-0.5(2)} = \mathbf{e^{-1}} \approx \mathbf{0.368}.$$

**(ii)** Since $X$ and $Y$ are independent ($\operatorname{Cov}(X, Y) = 0$) and the second parameter is variance:
- $\text{Mean} = E[2X - Y] = 2(10) - 5 = \mathbf{15}$.
- $\text{Var} = \operatorname{Var}(2X - Y) = 2^2(4) + (-1)^2(9) = 16 + 9 = 25 \implies \text{SD} = \sqrt{25} = \mathbf{5}$.

*(Trap check: variances **add** when subtracting independent variables!)*

</details>

---

### Checkpoint Q6
**Topic:** CLT Confidence Interval & $\chi^2$ Degrees of Freedom (NAT) • **Source:** Page 5 • **Cards:** [Card 07](../card-07/README.md), [Card 08](../card-08/README.md)

**(i)** Population has $\mu = 50$, $\sigma = 12$; sample $n = 36$ yields $\bar{x} = 53$. Find standard error and 95% CI ($z = 1.96$).
**(ii)** Degrees of freedom for a $\chi^2$ independence test on a $3 \times 4$ table?

<details>
<summary>Reveal Answer</summary>

**(i)**
- Standard error: $\text{SE} = \dfrac{\sigma}{\sqrt{n}} = \dfrac{12}{\sqrt{36}} = \dfrac{12}{6} = \mathbf{2}$.
- 95% confidence interval:
  $$\bar{x} \pm z_{0.025}\,\text{SE} = 53 \pm 1.96(2) = 53 \pm 3.92 = \mathbf{[49.08,\; 56.92]}.$$

**(ii)** For an $r \times c$ contingency table ($r = 3$, $c = 4$):
$$\text{df} = (r - 1)(c - 1) = (3 - 1)(4 - 1) = 2 \times 3 = \mathbf{6}.$$

</details>

---

## Module 4 — Vector Spaces, Rank-Nullity, Matrices & Linear Systems

### Checkpoint Q7
**Topic:** Rank-Nullity & Linear Systems • **Source:** Page 6 • **Cards:** [Card 09](../card-09/README.md), [Card 11](../card-11/README.md)

A $4 \times 6$ matrix $A$ has $\operatorname{rank}(A) = 3$. Find:
**(i)** $\dim N(A)$,
**(ii)** $\dim N(A^T)$, and
**(iii)** if $\operatorname{rank}([A \mid b]) = 3$, how many solutions does $Ax = b$ have?

<details>
<summary>Reveal Answer</summary>

Here $m = 4$ rows, $n = 6$ columns, and $r = 3$.

**(i)** By Rank-Nullity:
$$\operatorname{nullity}(A) = \dim N(A) = n - r = 6 - 3 = \mathbf{3}.$$

**(ii)** Left null space dimension:
$$\dim N(A^T) = m - r = 4 - 3 = \mathbf{1}.$$

**(iii)** Since $\operatorname{rank}(A) = \operatorname{rank}([A \mid b]) = 3$, the system is **consistent**. Because $r = 3 < 6 = n$, there are **infinitely many solutions** with $n - r = \mathbf{3}$ **free variables**.

</details>

---

### Checkpoint Q8
**Topic:** Determinant Scaling & Idempotent Matrix (NAT) • **Source:** Page 6 • **Card:** [Card 10](../card-10/README.md)

**(i)** $A$ is $3 \times 3$ with $\det(A) = 4$; compute $\det(2A^{-1})$.
**(ii)** If $P$ is a $5 \times 5$ idempotent matrix ($P^2 = P$) with $\operatorname{tr}(P) = 3$, find $\operatorname{rank}(P)$.

<details>
<summary>Reveal Answer</summary>

**(i)** Since $A$ is $3 \times 3$, scaling pulls out $2^3 = 8$:
$$\det(2A^{-1}) = 2^3 \det(A^{-1}) = \frac{8}{\det(A)} = \frac{8}{4} = \mathbf{2}.$$

**(ii)** Eigenvalues of an idempotent matrix satisfy $\lambda^2 = \lambda \implies \lambda \in \{0, 1\}$, and it is diagonalizable. Therefore the number of eigenvalues equal to $1$ equals both its trace and its rank:
$$\operatorname{rank}(P) = \operatorname{tr}(P) = \mathbf{3}.$$

</details>

---

## Module 5 — Projections, Eigenvalues, Quadratic Forms & SVD

### Checkpoint Q9
**Topic:** Eigenvalues & Cayley–Hamilton • **Source:** Page 8 • **Card:** [Card 13](../card-13/README.md)

For $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$:
**(i)** find its eigenvalues,
**(ii)** find eigenvalues of $A^2 + 3I$, and
**(iii)** express $A^{-1}$ via Cayley–Hamilton.

<details>
<summary>Reveal Answer</summary>

**(i)** $\operatorname{tr}(A) = 4 + 3 = 7$, $\det(A) = 4(3) - 1(2) = 10$.
The characteristic equation is:
$$\lambda^2 - 7\lambda + 10 = 0 \implies (\lambda - 5)(\lambda - 2) = 0 \implies \lambda = \mathbf{5,\; 2}.$$

**(ii)** If $A$ has eigenvalue $\lambda$, then $A^2 + 3I$ has eigenvalue $\lambda^2 + 3$:
- For $\lambda = 5$: $5^2 + 3 = \mathbf{28}$.
- For $\lambda = 2$: $2^2 + 3 = \mathbf{7}$.

**(iii)** By Cayley–Hamilton, $A$ satisfies its own characteristic equation:
$$A^2 - 7A + 10I = 0.$$
Multiply both sides by $A^{-1}$:
$$A - 7I + 10A^{-1} = 0 \implies A^{-1} = \mathbf{\frac{7I - A}{10}}.$$
*(Check: $\frac{1}{10}\begin{bmatrix} 3 & -1 \\ -2 & 4 \end{bmatrix}\begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix} = \frac{1}{10}\begin{bmatrix} 10 & 0 \\ 0 & 10 \end{bmatrix} = I$.)*

</details>

---

### Checkpoint Q10
**Topic:** Projection & SVD Norms (NAT) • **Source:** Page 8 • **Cards:** [Card 12](../card-12/README.md), [Card 15](../card-15/README.md)

**(i)** Project $b = [1, 2, 2]^T$ onto $a = [1, 0, 1]^T$.
**(ii)** A $3 \times 2$ matrix $A$ has $A^TA$ with eigenvalues $9$ and $4$. Find its singular values, $\|A\|_2$, and $\|A\|_F$.

<details>
<summary>Reveal Answer</summary>

**(i)**
$$a^T b = 1(1) + 0(2) + 1(2) = 3, \qquad a^T a = 1^2 + 0^2 + 1^2 = 2.$$
$$p = \frac{a^T b}{a^T a}\,a = \frac{3}{2}\begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} = \mathbf{\begin{bmatrix} 1.5 \\ 0 \\ 1.5 \end{bmatrix}}.$$

**(ii)** Singular values are $\sigma_i = \sqrt{\lambda_i(A^TA)}$:
- **Singular values:** $\sqrt{9} = \mathbf{3}$ and $\sqrt{4} = \mathbf{2}$.
- **Spectral norm:** $\|A\|_2 = \sigma_1 = \mathbf{3}$.
- **Frobenius norm:** $\|A\|_F = \sqrt{\sigma_1^2 + \sigma_2^2} = \sqrt{9 + 4} = \mathbf{\sqrt{13}} \approx \mathbf{3.606}$.

</details>

---

## Module 6 — Limits, L'Hôpital's Rule, Continuity & Differentiability

### Checkpoint Q11
**Topic:** Limits & Indeterminate Forms (NAT) • **Source:** Page 9 • **Card:** [Card 16](../card-16/README.md)

Evaluate:
**(i)** $\displaystyle \lim_{x \to 0} \frac{1 - \cos 2x}{x^2}$,
**(ii)** $\displaystyle \lim_{x \to \infty} \left(1 + \frac{3}{x}\right)^{2x}$,
**(iii)** $\displaystyle \lim_{x \to 0} \frac{e^x - 1 - x}{x^2}$.

<details>
<summary>Reveal Answer</summary>

**(i)** Using $\lim_{u \to 0} \dfrac{1 - \cos u}{u^2} = \dfrac{1}{2}$ with $u = 2x$:
$$\lim_{x \to 0} 4 \cdot \frac{1 - \cos 2x}{(2x)^2} = 4\left(\frac{1}{2}\right) = \mathbf{2}.$$

**(ii)** $1^\infty$ indeterminate form:
$$\exp\!\left(\lim_{x \to \infty} \frac{3}{x}\cdot 2x\right) = \mathbf{e^6}.$$

**(iii)** $0/0$ form — apply L'Hôpital's Rule twice (or use Taylor $e^x = 1 + x + \frac{x^2}{2} + \cdots$):
$$\lim_{x \to 0} \frac{e^x - 1 - x}{x^2} = \lim_{x \to 0} \frac{e^x - 1}{2x} = \lim_{x \to 0} \frac{e^x}{2} = \mathbf{\frac{1}{2}}.$$

</details>

---

### Checkpoint Q12
**Topic:** Continuity & Leibniz Rule • **Source:** Page 9 • **Card:** [Card 17](../card-17/README.md)

**(i)** Find $k$ so that $f(x) = \dfrac{\sin 3x}{x}$ ($x \neq 0$) and $f(0) = k$ is continuous at $0$.
**(ii)** Find $g'(x)$ for $g(x) = \displaystyle \int_x^{x^2} e^{-t^2}\,dt$.

<details>
<summary>Reveal Answer</summary>

**(i)** Continuity at $x = 0$ requires $k = \lim_{x \to 0} f(x)$:
$$\lim_{x \to 0} 3 \cdot \frac{\sin 3x}{3x} = 3(1) = 3 \implies k = \mathbf{3}.$$

**(ii)** By Leibniz's integral rule with $u(x) = x$, $v(x) = x^2$, and $f(t) = e^{-t^2}$:
$$g'(x) = f(v(x))\,v'(x) - f(u(x))\,u'(x) = e^{-(x^2)^2}(2x) - e^{-x^2}(1) = \mathbf{2x\,e^{-x^4} - e^{-x^2}}.$$

</details>

---

## Module 7 — Mean Value Theorems & Taylor / Maclaurin Series

### Checkpoint Q13
**Topic:** MVT & Maclaurin Coefficient (NAT) • **Source:** Page 10 • **Cards:** [Card 18](../card-18/README.md), [Card 19](../card-19/README.md)

**(i)** Find $c \in (0, 2)$ guaranteed by Lagrange MVT for $f(x) = x^3$ on $[0, 2]$.
**(ii)** Find the coefficient of $x^3$ in the Maclaurin series of $(1 + x)e^x$.

<details>
<summary>Reveal Answer</summary>

**(i)** By Lagrange's MVT:
$$f'(c) = \frac{f(2) - f(0)}{2 - 0} \implies 3c^2 = \frac{8 - 0}{2} = 4 \implies c^2 = \frac{4}{3} \implies c = \mathbf{\frac{2}{\sqrt{3}}} \approx \mathbf{1.155}.$$
*(We keep only the positive root since $c \in (0, 2)$.)*

**(ii)** Expand $e^x$:
$$(1 + x)\left(1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots\right).$$
The $x^3$ term comes from $1 \cdot \dfrac{x^3}{3!} + x \cdot \dfrac{x^2}{2!}$:
$$\text{coeff of } x^3 = \frac{1}{6} + \frac{1}{2} = \frac{1 + 3}{6} = \mathbf{\frac{2}{3}}.$$

</details>

---

## Module 8 — Maxima, Minima, Convexity & Single-Variable Optimization

### Checkpoint Q14
**Topic:** Global Extrema on Closed Interval (NAT) • **Source:** Page 11 • **Card:** [Card 20](../card-20/README.md)

Find the global minimum and global maximum of $f(x) = x^3 - 3x^2 + 2$ on $[-1, 3]$.

<details>
<summary>Reveal Answer</summary>

Find interior critical points:
$$f'(x) = 3x^2 - 6x = 3x(x - 2) = 0 \implies x = 0,\; 2.$$
Both lie inside $(-1, 3)$. Evaluate $f$ at all critical points **and both endpoints**:
- $f(-1) = (-1) - 3(1) + 2 = \mathbf{-2}$
- $f(0) = 0 - 0 + 2 = \mathbf{2}$
- $f(2) = 8 - 12 + 2 = \mathbf{-2}$
- $f(3) = 27 - 27 + 2 = \mathbf{2}$

Therefore:
- **Global minimum:** $\mathbf{-2}$ (attained at $x = -1$ and $x = 2$).
- **Global maximum:** $\mathbf{2}$ (attained at $x = 0$ and $x = 3$).

</details>

---

### Checkpoint Q15
**Topic:** Higher-Order Derivative Test • **Source:** Page 11 • **Card:** [Card 20](../card-20/README.md)

Classify the stationary point $x = 0$ for **(i)** $f(x) = x^4$ and **(ii)** $g(x) = x^3$.

<details>
<summary>Reveal Answer</summary>

**(i)** $f'(0) = f''(0) = f'''(0) = 0$, and the first nonzero derivative is:
$$f^{(4)}(0) = 24 > 0 \quad (\text{even order, positive}) \implies \mathbf{\text{local \& global minimum}}.$$

**(ii)** $g'(0) = g''(0) = 0$, and the first nonzero derivative is:
$$g'''(0) = 6 \neq 0 \quad (\text{odd order}) \implies \mathbf{\text{inflection point (neither max nor min)}}.$$

</details>

---

### Checkpoint Q16
**Topic:** Convexity & Jensen's Inequality • **Source:** Page 11 • **Card:** [Card 21](../card-21/README.md)

**(i)** On which intervals is $f(x) = x^4 - 6x^2 + 5$ convex?
**(ii)** For any RV $X$ with $E[X] = 3$, give a guaranteed lower bound on $E[e^X]$.

<details>
<summary>Reveal Answer</summary>

**(i)** Compute the second derivative:
$$f'(x) = 4x^3 - 12x, \qquad f''(x) = 12x^2 - 12 = 12(x^2 - 1).$$
Convexity holds where $f''(x) \ge 0 \iff x^2 \ge 1 \iff |x| \ge 1$:
$$\mathbf{(-\infty, -1] \cup [1, \infty)}.$$

**(ii)** Since $g(x) = e^x$ is convex ($g''(x) = e^x > 0$ everywhere), Jensen's inequality gives:
$$E[e^X] \ge e^{E[X]} = \mathbf{e^3}.$$

</details>
