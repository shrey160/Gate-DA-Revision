# Card 04: Relational Algebra Operators & Join Bounds

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M2 — Relational Algebra & Tuple Relational Calculus (TRC) |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q3](../checkpoints/README.md#checkpoint-q3) |
| **Cross-Subject Bridges** | Downstream: [Card 05](../card-05/README.md) (Relational Division), [Card 07](../card-07/README.md) (SQL bag semantics & fan-out) |

## Front Prompt
What are the core RA operators, set-compatibility rules, and join cardinality bounds?

## Core Card Content
- **Unary:** Selection $\sigma_p(R)$ (filters rows), Projection $\pi_A(R)$ (picks columns & removes duplicates), Rename $\rho_S(R)$.
- **Set ops:** $R \cup S$, $R - S$, $R \cap S$ require **union-compatible** schemas (same degree & matching domains).
- **Product & Joins:**
  - $R \times S$ has $|R| \cdot |S|$ rows.
  - Theta join: $R \bowtie_\theta S = \sigma_\theta(R \times S)$.
  - Natural join: $R \bowtie S$ equates all shared attribute names and keeps one copy of each.
- **Join Cardinality Bounds** ($|R| = m$, $|S| = n$):
  - General join: $[0,\; m \cdot n]$.
  - If `R.fk` references `S.pk`: $\max = m$ (and $\min = m$ if `R.fk` is `NOT NULL`).

> **Exam Trap:** Classical RA $\pi$ eliminates duplicates; SQL `SELECT` preserves them unless `DISTINCT` is written.

## Deeper Explanation
- **Minimal complete basis:** The 6 basic operators are $\{\sigma, \pi, \times, \cup, -, \rho\}$. All others ($\cap$, $\bowtie$, $\div$) are derived: e.g., $R \cap S = R - (R - S)$.
- **Row-count monotonicity:** Neither $\sigma_p(R)$ nor $\pi_A(R)$ can ever *increase* tuple count ($|\sigma_p(R)| \le |R|$, $|\pi_A(R)| \le |R|$). Notice $|\pi_A(R)|$ strictly shrinks whenever duplicate projections occur.
- **Natural join with zero shared attributes:** If $R$ and $S$ share no attribute names, the vacuous equality condition is always true, so $R \bowtie S = R \times S$ ($m \cdot n$ rows).
- **Duplicate matching keys multiply:** In a general natural join $R \bowtie S$, if key value $k$ appears $a$ times in $R$ and $b$ times in $S$, it contributes $a \times b$ tuples to the output.
- **Union compatibility ≠ same tuple count:** $R(A, B)$ with 2 rows and $S(C, D)$ with 100 rows are union-compatible if $\text{dom}(A) \approx \text{dom}(C)$ and $\text{dom}(B) \approx \text{dom}(D)$. Tuple count is irrelevant.

## Simple Worked Example
Let $R(K, X) = \{(1, a), (1, b), (2, c)\}$ ($|R| = 3$) and $S(K, Y) = \{(1, p), (1, q), (3, r)\}$ ($|S| = 3$).
- **Projection:** $|\pi_K(R)| = |\{(1), (2)\}| = 2$ (duplicate `1` collapsed under set semantics).
- **Natural join $R \bowtie S$:** Shared attribute is $K$.
  - $K = 1$: 2 rows in $R$ $\times$ 2 rows in $S$ $= 4$ rows: `(1,a,p), (1,a,q), (1,b,p), (1,b,q)`.
  - $K = 2$: 0 matches in $S$.
  - $K = 3$: 0 matches in $R$.
  - Total: $|R \bowtie S| = \mathbf{4}$ (within general bound $[0, 3 \times 3] = [0, 9]$).

## Practice & Cross-Links
- **Checkpoints:** [Q3](../checkpoints/README.md#checkpoint-q3)
- **Related PYQs:** [Q09](../../../Pyqs/dbms-warehousing/q09/README.md), [Q10](../../../Pyqs/dbms-warehousing/q10/README.md), [Q12](../../../Pyqs/dbms-warehousing/q12/README.md)
- **Navigation:** [← Previous](../card-03/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-05/README.md)
