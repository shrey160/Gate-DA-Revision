# Card 02: Relational Model & Keys

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M1 — ER Model, Relational Model, Keys & Integrity Constraints |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | [Checkpoint Q2](../checkpoints/README.md#checkpoint-q2) |
| **Cross-Subject Bridges** | Upstream: [Maths — Counting](../../maths/README.md) (Inclusion-Exclusion) • Downstream: [Card 10](../card-10/README.md) (Closure & CK Shortcut), [Card 11](../card-11/README.md) (Prime attributes in 2NF/3NF) |

## Front Prompt
Define degree, cardinality, superkey, candidate key, prime attribute, and superkey counting.

## Core Card Content
- **Degree (arity):** Number of attributes (columns). **Cardinality:** Number of tuples (rows) in an instance.
- **Superkey (SK):** Attribute set that uniquely identifies every tuple in all legal instances ($K^+ = R$).
- **Candidate Key (CK):** Inclusion-minimal superkey (removing any attribute breaks uniqueness). Not necessarily the smallest-size key.
- **Prime attribute:** Appears in at least one candidate key. **Primary key:** One chosen CK (no `NULL`s).
- **Superkey Count:** For a schema of $n$ attributes and one CK of size $k$, count $= 2^{n-k}$. For multiple CKs, use Inclusion-Exclusion:
  $$|S(K_1) \cup S(K_2)| = |S(K_1)| + |S(K_2)| - |S(K_1 \cup K_2)|$$

> **Exam Trap:** Keys are schema rules over all legal instances, never deduced just because values look unique in a sample snapshot.

## Deeper Explanation
- **Inclusion-minimal vs. minimum cardinality:** A relation can simultaneously have two candidate keys of *different* sizes—for example, `{A}` (size 1) and `{B, C}` (size 2). `{B, C}` is still a candidate key because neither `{B}` nor `{C}` alone is a superkey; it does *not* lose CK status just because `{A}` is smaller.
- **Every superset of a CK is a SK:** If $K$ uniquely determines all attributes of $R$, adding any subset of the remaining $n - |K|$ attributes still preserves uniqueness. That is why a single CK of size $k$ generates $2^{n-k}$ superkeys.
- **Inclusion-exclusion intersection:** The set of superkeys containing *both* $K_1$ and $K_2$ is the set of supersets of $K_1 \cup K_2$, whose count is $2^{n - |K_1 \cup K_2|}$—**not** $2^{n - |K_1| - |K_2|}$ (which double-subtracts when $K_1$ and $K_2$ overlap!).
- **Prime vs. non-prime:** An attribute is prime if it belongs to *any* candidate key, not just the chosen primary key. This distinction is critical for 2NF and 3NF checks.
- **Maximum possible candidate keys (Sperner's theorem):** For a relation of $n$ attributes, the largest antichain of CKs has size $\binom{n}{\lfloor n/2 \rfloor}$.

## Simple Worked Example
Let $R(A, B, C, D, E)$ ($n = 5$) have candidate keys $K_1 = \{A, B\}$ and $K_2 = \{B, C\}$. Notice they overlap on $B$!
- $|S(K_1)| = 2^{5 - 2} = 2^3 = 8$
- $|S(K_2)| = 2^{5 - 2} = 2^3 = 8$
- $K_1 \cup K_2 = \{A, B, C\}$ (size **3**, not 4!) $\implies |S(K_1 \cup K_2)| = 2^{5 - 3} = 2^2 = 4$
- Total distinct superkeys $= 8 + 8 - 4 = \mathbf{12}$.
- Prime attributes: $\{A, B, C\}$; Non-prime attributes: $\{D, E\}$.

## Practice & Cross-Links
- **Checkpoints:** [Q2](../checkpoints/README.md#checkpoint-q2)
- **Related PYQs:** [Q05](../../../Pyqs/dbms-warehousing/q05/README.md), [Q06](../../../Pyqs/dbms-warehousing/q06/README.md), [Q07](../../../Pyqs/dbms-warehousing/q07/README.md)
- **Navigation:** [← Previous](../card-01/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-03/README.md)
