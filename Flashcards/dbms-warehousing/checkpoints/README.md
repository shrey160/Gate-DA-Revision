# DBMS & Data Warehousing — Worked Checkpoints (Q1–Q16)

> All 16 embedded revision checkpoints from [`GATE_DA_DBMS_Warehousing_Flashcards.pdf`](../../GATE_DA_DBMS_Warehousing_Flashcards.pdf). Cover/solve each problem on paper **before** revealing the answer!
>
> **Navigation:** [← All DBMS Flashcards](../README.md) • [Revision Bank (56 Q&A)](../../../Pyqs/dbms-warehousing/README.md)

| Checkpoint | Topic | Module | Related Card(s) |
| :---: | :--- | :---: | :--- |
| [Q1](#checkpoint-q1) | ER Mapping | M1 | [Card 01](../card-01/README.md), [Card 03](../card-03/README.md) |
| [Q2](#checkpoint-q2) | Superkey Counting (NAT) | M1 | [Card 02](../card-02/README.md) |
| [Q3](#checkpoint-q3) | RA Join Cardinality (NAT) | M2 | [Card 04](../card-04/README.md) |
| [Q4](#checkpoint-q4) | Division & Empty Set | M2 | [Card 05](../card-05/README.md), [Card 06](../card-06/README.md) |
| [Q5](#checkpoint-q5) | SQL LEFT JOIN & Grouping Trace | M3 | [Card 07](../card-07/README.md), [Card 08](../card-08/README.md), [Card 09](../card-09/README.md) |
| [Q6](#checkpoint-q6) | NOT IN vs NOT EXISTS | M3 | [Card 08](../card-08/README.md), [Card 09](../card-09/README.md) |
| [Q7](#checkpoint-q7) | Closure & Candidate Keys | M4 | [Card 10](../card-10/README.md), [Card 11](../card-11/README.md) |
| [Q8](#checkpoint-q8) | 3NF vs BCNF Tradeoff | M4 | [Card 11](../card-11/README.md), [Card 12](../card-12/README.md) |
| [Q9](#checkpoint-q9) | File Block Arithmetic (NAT) | M5 | [Card 13](../card-13/README.md) |
| [Q10](#checkpoint-q10) | B+ Tree Internal Node Order (NAT) | M5 | [Card 14](../card-14/README.md), [Card 15](../card-15/README.md) |
| [Q11](#checkpoint-q11) | Sparse Primary Index Blocks (NAT) | M5 | [Card 14](../card-14/README.md), [Card 15](../card-15/README.md) |
| [Q12](#checkpoint-q12) | Scaling Calculations (NAT) | M6 | [Card 17](../card-17/README.md) |
| [Q13](#checkpoint-q13) | Binning & Compression | M6 | [Card 18](../card-18/README.md), [Card 19](../card-19/README.md) |
| [Q14](#checkpoint-q14) | Data Cube Cuboids vs Cells (NAT) | M7 | [Card 22](../card-22/README.md), [Card 23](../card-23/README.md) |
| [Q15](#checkpoint-q15) | Weighted Mean & Mergeable Variance (NAT) | M7 | [Card 24](../card-24/README.md) |
| [Q16](#checkpoint-q16) | Measure Categorization & Additivity | M7 | [Card 24](../card-24/README.md) |

---

## Module 1 Checkpoints

### Checkpoint Q1
**Topic:** ER Mapping • **Source:** PDF Page 3 • **Cards:** [Card 01](../card-01/README.md), [Card 03](../card-03/README.md)

A university tracks Students (each in exactly 1 Department; multiple phone numbers), Departments (0 or more students), and Courses (M:N enrolment with Grade; students may retake a course in a later semester). How many relations are needed, and what is the PK of `Enrolment`?

<details>
<summary>Reveal Answer</summary>

**5 relations:**
1. `Department(dept_id PK, ...)`
2. `Student(sid PK, ..., dept_id FK NOT NULL)`
3. `Phone(sid FK, number, PK(sid, number))`
4. `Course(cid PK, ...)`
5. `Enrolment(sid FK, cid FK, semester, grade, PK(sid, cid, semester))`

Because retakes are allowed, `(sid, cid)` alone is not unique—`semester` must be included in the composite primary key.

</details>

---

### Checkpoint Q2
**Topic:** Superkey Counting (NAT) • **Source:** PDF Page 3 • **Card:** [Card 02](../card-02/README.md)

Relation $R(A, B, C, D)$ has exactly two candidate keys: $\{A\}$ and $\{B, C\}$. How many distinct superkeys does $R$ have?

<details>
<summary>Reveal Answer</summary>

**10 superkeys.**
- Superkeys containing $\{A\}$: $2^{4-1} = 8$
- Superkeys containing $\{B, C\}$: $2^{4-2} = 4$
- Superkeys containing both $\{A, B, C\}$: $2^{4-3} = 2$

By inclusion-exclusion: $8 + 4 - 2 = 10$.

</details>

---

## Module 2 Checkpoints

### Checkpoint Q3
**Topic:** RA Join Cardinality (NAT) • **Source:** PDF Page 5 • **Card:** [Card 04](../card-04/README.md)

Relation $R$ has $100$ tuples and $S$ has $40$ tuples. Attribute `R.fk` is a `NOT NULL` foreign key referencing primary key `S.pk`. What are the minimum and maximum possible tuples in $R \bowtie_{R.\text{fk} = S.\text{pk}} S$?

<details>
<summary>Reveal Answer</summary>

**Min = 100, Max = 100.**

Because `R.fk` is `NOT NULL` and references a primary key in $S$, every single row of $R$ matches **exactly one** row of $S$. (If `R.fk` were nullable, min would be $0$ and max $100$.)

</details>

---

### Checkpoint Q4
**Topic:** Division & Empty Set • **Source:** PDF Page 5 • **Cards:** [Card 05](../card-05/README.md), [Card 06](../card-06/README.md)

Given `Takes(sid, cid) = {(1, A), (1, B), (2, A), (3, B)}` and `Required(cid) = {(A), (B)}`, evaluate `Takes ÷ Required`. What changes if `Required = ∅`?

<details>
<summary>Reveal Answer</summary>

- With `Required = {A, B}`: only **`{1}`** qualifies (`2` misses `B`; `3` misses `A`).
- If `Required = ∅`: `Missing` is empty, so `Takes ÷ ∅` returns all candidates in $\pi_{\text{sid}}(\text{Takes}) = \{1, 2, 3\}$ (or all of `Student` if using TRC over `Student(s)`).

</details>

---

## Module 3 Checkpoints

### Checkpoint Q5
**Topic:** SQL LEFT JOIN & Grouping Trace • **Source:** PDF Page 6 • **Cards:** [Card 07](../card-07/README.md), [Card 08](../card-08/README.md), [Card 09](../card-09/README.md)

`Customer(cid, region) = {(1, 'N'), (2, 'N'), (3, 'S'), (4, 'S')}`
`Orders(oid, cid, amt) = {(10, 1, 100), (11, 1, 50), (12, 2, NULL), (13, 3, 200)}`

Trace:
```sql
SELECT c.region, COUNT(o.oid), COUNT(*), SUM(o.amt)
FROM Customer c
LEFT JOIN Orders o ON o.cid = c.cid
GROUP BY c.region
HAVING COUNT(o.oid) >= 2;
```

<details>
<summary>Reveal Answer</summary>

Returns **1 row: `('N', 3, 3, 150)`**.

- For `'N'`: 3 matched orders (`oid` 10, 11, 12; `NULL` `amt` ignored in `SUM = 150`), so `COUNT(o.oid) = 3`, `COUNT(*) = 3`.
- For `'S'`: customer 3 has 1 order (`oid` 13), customer 4 gets a `NULL`-extended row → `COUNT(o.oid) = 1` (fails `HAVING COUNT(o.oid) >= 2`), while `COUNT(*)` would have been `2`!

</details>

---

### Checkpoint Q6
**Topic:** NOT IN vs NOT EXISTS • **Source:** PDF Page 7 • **Cards:** [Card 08](../card-08/README.md), [Card 09](../card-09/README.md)

Table `A(x) = {1, 2, 3}` and `B(y) = {1, NULL}`. What do the following return?
- (i) `SELECT x FROM A WHERE x NOT IN (SELECT y FROM B);`
- (ii) `SELECT x FROM A WHERE NOT EXISTS (SELECT 1 FROM B WHERE B.y = A.x);`

<details>
<summary>Reveal Answer</summary>

- **(i) Empty set (0 rows):** For `x = 1`, `1 <> 1` is `FALSE`. For `x = 2` and `3`, `x <> NULL` evaluates to `UNKNOWN`, so `TRUE AND UNKNOWN = UNKNOWN` and the row is dropped.
- **(ii) `{2, 3}`:** For `x = 2` and `3`, `B.y = A.x` is `FALSE` (for `1`) or `UNKNOWN` (for `NULL`), so the inner subquery returns no rows and `NOT EXISTS` is `TRUE`.

</details>

---

## Module 4 Checkpoints

### Checkpoint Q7
**Topic:** Closure & Candidate Keys • **Source:** PDF Page 8 • **Cards:** [Card 10](../card-10/README.md), [Card 11](../card-11/README.md)

Given $R(A, B, C, D, E)$ with $F = \{A \to B,\; BC \to D,\; D \to E\}$, find all candidate keys and check if $R$ is in 2NF.

<details>
<summary>Reveal Answer</summary>

- $A$ and $C$ never appear on any RHS, so both are mandatory in every candidate key.
- Closure: $(AC)^+ = AC \xrightarrow{A\to B} ABC \xrightarrow{BC\to D} ABCD \xrightarrow{D\to E} ABCDE$.
- Thus **`{A, C}`** is the unique candidate key.
- **Not in 2NF:** Non-prime attribute $B$ partially depends on $A$ (a proper subset of $AC$).

</details>

---

### Checkpoint Q8
**Topic:** 3NF vs BCNF Tradeoff • **Source:** PDF Page 8 • **Cards:** [Card 11](../card-11/README.md), [Card 12](../card-12/README.md)

For $R(A, B, C)$ with $F = \{AB \to C,\; C \to B\}$:
- (i) What is its highest normal form?
- (ii) Is the BCNF split $R_1(C, B)$, $R_2(A, C)$ lossless and dependency-preserving?

<details>
<summary>Reveal Answer</summary>

Candidate keys are $AB$ and $AC$ (all attributes $A, B, C$ are prime).
- **(i) Highest normal form: 3NF.** The FD $C \to B$ violates BCNF since $C$ is not a superkey, but satisfies 3NF since $B$ is prime.
- **(ii) Lossless: Yes** ($R_1 \cap R_2 = C$ and $C \to CB$). **Dependency-preserving: No** ($AB \to C$ cannot be checked locally within $R_1$ or $R_2$).

</details>

---

## Module 5 Checkpoints

### Checkpoint Q9
**Topic:** File Block Arithmetic (NAT) • **Source:** PDF Page 10 • **Card:** [Card 13](../card-13/README.md)

A file has $N = 1000$ fixed-length records of size $r = 100$ bytes, stored in blocks with usable payload $B = 1024$ bytes. Find the blocks needed under (i) unspanned and (ii) idealized spanned (zero overhead) storage.

<details>
<summary>Reveal Answer</summary>

- **(i) Unspanned:** $\text{bfr} = \lfloor 1024 / 100 \rfloor = 10$ records/block $\implies \lceil 1000 / 10 \rceil = \mathbf{100}$ **blocks**.
- **(ii) Spanned:** $\lceil (1000 \times 100) / 1024 \rceil = \lceil 97.66 \rceil = \mathbf{98}$ **blocks**.

</details>

---

### Checkpoint Q10
**Topic:** B+ Tree Internal Node Order (NAT) • **Source:** PDF Page 10 • **Cards:** [Card 14](../card-14/README.md), [Card 15](../card-15/README.md)

In a B+ tree, usable internal page size $B = 512$ bytes, search key $K = 12$ bytes, and block pointer $P_{\text{block}} = 8$ bytes. What is the maximum order $p$ (number of child pointers) of an internal node?

<details>
<summary>Reveal Answer</summary>

**$p = 26$.**

Solve:
$$8p + 12(p - 1) \le 512 \implies 20p - 12 \le 512 \implies 20p \le 524 \implies p \le 26.2$$

Taking the floor gives **$p = 26$ pointers** (and $25$ separator keys).

</details>

---

### Checkpoint Q11
**Topic:** Sparse Primary Index Blocks (NAT) • **Source:** PDF Page 10 • **Cards:** [Card 14](../card-14/README.md), [Card 15](../card-15/README.md)

An ordered file spans $1000$ data blocks. A 1st-level sparse primary index has $8$-byte keys, $8$-byte block pointers, and $256$ bytes usable payload per index block. How many index blocks are needed?

<details>
<summary>Reveal Answer</summary>

**63 index blocks.**

- Entry size $= 8 + 8 = 16\text{ B}$
- Entries per index block $\text{bfr}_i = \lfloor 256 / 16 \rfloor = 16$
- A sparse primary index needs 1 entry per data block ($1000$ entries) $\implies \lceil 1000 / 16 \rceil = \lceil 62.5 \rceil = \mathbf{63}$ **blocks**.

</details>

---

## Module 6 Checkpoints

### Checkpoint Q12
**Topic:** Scaling Calculations (NAT) • **Source:** PDF Page 12 • **Card:** [Card 17](../card-17/README.md)

- (i) Training range is $[20, 80]$, scaled via Min-Max to $[0, 1]$. What do $x = 50$ and future test value $x = 110$ map to (unclipped)?
- (ii) Find $j$ for decimal scaling of $[-120, 45, 90]$.

<details>
<summary>Reveal Answer</summary>

- **(i)** $x = 50 \to (50 - 20)/60 = \mathbf{0.5}$; $\quad x = 110 \to (110 - 20)/60 = \mathbf{1.5}$ (exceeds $1$ because unclipped).
- **(ii)** $\max |x| = 120$. Since $120 / 10^2 = 1.2 \ge 1$ and $120 / 10^3 = 0.120 < 1$, **$j = 3$**, giving **`[-0.120, 0.045, 0.090]`**.

</details>

---

### Checkpoint Q13
**Topic:** Binning & Compression • **Source:** PDF Page 12 • **Cards:** [Card 18](../card-18/README.md), [Card 19](../card-19/README.md)

- (i) Partition `[2, 4, 6, 8, 10, 30]` into 2 equal-frequency bins and apply bin-mean smoothing.
- (ii) A $500\text{ KB}$ dataset compresses to $125\text{ KB}$. Find Compression Ratio and Space Saving.

<details>
<summary>Reveal Answer</summary>

- **(i)** Bins are `[2, 4, 6]` (mean $= 4$) and `[8, 10, 30]` (mean $= 48/3 = 16$) $\implies$ smoothed: **`[4, 4, 4, 16, 16, 16]`**.
- **(ii)** $\text{CR} = 500 / 125 = \mathbf{4.0}$; $\quad \text{Space Saving} = 1 - 125/500 = \mathbf{0.75\;(75\%)}$.

</details>

---

## Module 7 Checkpoints

### Checkpoint Q14
**Topic:** Data Cube Cuboids vs Cells (NAT) • **Source:** PDF Page 15 • **Cards:** [Card 22](../card-22/README.md), [Card 23](../card-23/README.md)

A 3D cube has flat dimensions with cardinalities $2$, $3$, and $4$. Find:
- (i) total cuboids,
- (ii) base cuboid cells, and
- (iii) total dense cube cells.
- (iv) If 3 dimensions instead have $3$, $4$, and $2$ hierarchy levels (excluding `ALL`), how many cuboids exist?

<details>
<summary>Reveal Answer</summary>

- **(i)** $2^3 = \mathbf{8}$ **cuboids**.
- **(ii)** Base cells $= 2 \times 3 \times 4 = \mathbf{24}$.
- **(iii)** Dense cube cells $= (2 + 1)(3 + 1)(4 + 1) = 3 \times 4 \times 5 = \mathbf{60}$.
- **(iv)** Hierarchy cuboids $= (3 + 1)(4 + 1)(2 + 1) = 4 \times 5 \times 3 = \mathbf{60}$.

</details>

---

### Checkpoint Q15
**Topic:** Weighted Mean & Mergeable Variance (NAT) • **Source:** PDF Page 15 • **Card:** [Card 24](../card-24/README.md)

- (i) Store A has 2 sales averaging 10; Store B has 8 sales averaging 20. Find the combined mean.
- (ii) Given $n = 3$, $S = 12$, $Q = 56$ (for `[2, 4, 6]`), compute population variance $\sigma^2$ and sample variance $s^2$.

<details>
<summary>Reveal Answer</summary>

- **(i)** Combined mean $= \dfrac{2 \times 10 + 8 \times 20}{2 + 8} = \dfrac{180}{10} = \mathbf{18}$ (not $15$).
- **(ii)**
  $$\sigma^2 = \frac{56}{3} - \left(\frac{12}{3}\right)^2 = \frac{56}{3} - 16 = \mathbf{\frac{8}{3}} \approx 2.67$$
  $$s^2 = \frac{56 - 144/3}{2} = \frac{56 - 48}{2} = \frac{8}{2} = \mathbf{4}$$

</details>

---

### Checkpoint Q16
**Topic:** Measure Categorization & Additivity • **Source:** PDF Page 15 • **Card:** [Card 24](../card-24/README.md)

Classify `SUM(revenue)`, `AVG(price)`, `MEDIAN(salary)`, and `End-of-Day Inventory` by (a) Distributive / Algebraic / Holistic and (b) Additive / Semi-additive / Non-additive.

<details>
<summary>Reveal Answer</summary>

| Measure | (a) Computation Class | (b) Additivity |
| :--- | :--- | :--- |
| `SUM(revenue)` | **Distributive** | **Additive** |
| `AVG(price)` | **Algebraic** | **Non-additive** |
| `MEDIAN(salary)` | **Holistic** | **Non-additive** |
| `End-of-Day Inventory` | **Distributive** (across stores at a fixed date) | **Semi-additive** (cannot sum across days) |

</details>
