# Artificial Intelligence (`ai`) — Revision Checkpoints (`Q1`–`Q16`)

All **16 embedded amber Checkpoint Cards** from [`GATE_DA_AI_Flashcards.pdf`](../../GATE_DA_AI_Flashcards.pdf), arranged by syllabus module. Cover/ignore the collapsible answer block, solve on scratch paper first, then verify.

> Combined PDF boxes (`Q6 & Q7` and `Q9 & Q10`) are split into individual anchored sections (`#checkpoint-q6`, `#checkpoint-q7`, `#checkpoint-q9`, `#checkpoint-q10`) so every card links directly to its exact checkpoint.

Back to [All AI Cards](../README.md) • [AI Revision Bank (`q01`–`q60`)](../../../Pyqs/ai/README.md)

---

## Module 1 — Uninformed Search (`Q1`–`Q2`)

### Checkpoint Q1
**Uninformed Search Complexity & Optimality (MCQ/NAT)** • *Source: Page 3* • *Cards:* [Card 01](../card-01/README.md), [Card 02](../card-02/README.md)

A search tree has branching factor $b = 3$, shallowest goal at depth $d = 4$, and max depth $m = 10$.
- **(i)** Compare the worst-case space order of **BFS** vs **IDDFS**.
- **(ii)** If step costs are unequal positive numbers, is **BFS** guaranteed optimal?

<details>
<summary>Reveal Answer</summary>

- **(i)** BFS requires $O(b^d) = O(3^4) = O(81)$ space; IDDFS requires only $O(bd) = O(3 \times 4) = O(12)$ linear space.
- **(ii)** **No** — BFS minimizes edge count (depth), not total path cost. Use **UCS** for unequal positive step costs.

</details>

---

### Checkpoint Q2
**Uniform-Cost Search (UCS) Trace (NAT)** • *Source: Page 3* • *Cards:* [Card 01](../card-01/README.md), [Card 02](../card-02/README.md)

Directed graph edges: $S \to A \;(2)$, $S \to B \;(5)$, $A \to C \;(4)$, $A \to G \;(10)$, $B \to G \;(2)$, $C \to G \;(1)$.

What optimal cost does **UCS** return from $S$ to $G$, and why doesn't it stop when $A$ generates $G$?

<details>
<summary>Reveal Answer</summary>

**Pop order:**
1. $S(0)$ → pushes $A(2), B(5)$
2. $A(2)$ → pushes $C(6), G(12)$
3. $B(5)$ → updates $G$ to $5 + 2 = 7$
4. $C(6)$ → alternative path $6 + 1 = 7$ ($G$ stays $7$)
5. $G(7)$ → **Goal popped!**

- **Optimal cost = `7`** (via $S \to B \to G$ or $S \to A \to C \to G$).
- **Why it doesn't stop early:** UCS runs the goal test **on pop**, never on generation, so suboptimal $G(12)$ is bypassed while cheaper frontier paths ($B(5), C(6)$) are still explored.

</details>

---

## Module 2 — Informed (Heuristic) Search (`Q3`–`Q5`)

### Checkpoint Q3
**A\* Search Expansion Trace (NAT)** • *Source: Page 5* • *Card:* [Card 04](../card-04/README.md)

Graph edges: $S \to A \;(2)$, $S \to B \;(5)$, $A \to G \;(10)$, $B \to G \;(2)$.
Heuristics: $h(S) = 6$, $h(A) = 8$, $h(B) = 1$, $h(G) = 0$.

List the exact order in which **A\*** pops nodes and the final path cost.

<details>
<summary>Reveal Answer</summary>

1. Pop **$S$** ($f = 0 + 6 = 6$) → Frontier: $A(f = 2 + 8 = 10)$, $B(f = 5 + 1 = 6)$.
2. Pop **$B$** ($f = 6$) → Frontier: $G(f = 7 + 0 = 7)$, $A(f = 10)$.
3. Pop **$G$** ($f = 7$) → **Goal reached!**

- **Pop order:** `S, B, G`
- **Final path cost:** **`7`** (node $A$ is never expanded).

</details>

---

### Checkpoint Q4
**Admissible vs Consistent Check (MCQ)** • *Source: Page 6* • *Card:* [Card 05](../card-05/README.md)

Edges: $S \to A \;(1)$, $S \to B \;(2)$, $A \to C \;(1)$, $B \to C \;(1)$, $C \to G \;(3)$.
Given $h(S) = 4$, $h(A) = 4$, $h(B) = 1$, $h(C) = 1$, $h(G) = 0$:

Is $h$ **admissible**? Is $h$ **consistent**?

<details>
<summary>Reveal Answer</summary>

- **True remaining costs:** $h^*(G) = 0$, $h^*(C) = 3$, $h^*(A) = 1 + 3 = 4$, $h^*(B) = 1 + 3 = 4$, $h^*(S) = \min(1+4, 2+4) = 5$.
- **Admissibility:** Check $0 \le h(n) \le h^*(n)$ for all nodes: $S: 4 \le 5$, $A: 4 \le 4$, $B: 1 \le 4$, $C: 1 \le 3$, $G: 0 \le 0$. **Yes, $h$ is admissible.**
- **Consistency:** Check edge $A \to C$:
  $$h(A) \le c(A, C) + h(C) \implies 4 \le 1 + 1 = 2 \quad (\text{FALSE!})$$
  **No, $h$ is NOT consistent.**

</details>

---

### Checkpoint Q5
**Combining Heuristics (MCQ)** • *Source: Page 6* • *Card:* [Card 06](../card-06/README.md)

If $h_1$ and $h_2$ are both admissible heuristics, which of $h_{\max} = \max(h_1, h_2)$, $h_{\text{avg}} = (h_1 + h_2)/2$, and $h_{\text{sum}} = h_1 + h_2$ are guaranteed admissible, and which is strongest?

<details>
<summary>Reveal Answer</summary>

- Both **$h_{\max}$** and **$h_{\text{avg}}$** are guaranteed admissible (since $\frac{h_1+h_2}{2} \le \max(h_1, h_2) \le h^*$).
- $h_{\text{sum}} = h_1 + h_2$ is **not** guaranteed admissible (can overestimate $h^*$).
- **$h_{\max}$** is the strongest: it dominates $h_1$, $h_2$, and $h_{\text{avg}}$, expanding the fewest nodes.

</details>

---

## Module 3 — Adversarial Search (`Q6`–`Q8`)

*Note: Checkpoints Q6 and Q7 appeared together in a single box on Page 7 of the PDF and are separated here for direct linking.*

### Checkpoint Q6
**Minimax Value Trace (NAT)** • *Source: Page 7 (Q6 & Q7 box)* • *Card:* [Card 08](../card-08/README.md)

Root **MAX** has two **MIN** children $B$ and $C$. $B$ has leaves $(3, 12, 8)$ and $C$ has leaves $(2, 4, 6)$, searched left-to-right.

Find the **Minimax value** at the root.

<details>
<summary>Reveal Answer</summary>

- $B = \min(3, 12, 8) = 3$
- $C = \min(2, 4, 6) = 2$
- $\text{Root MAX} = \max(3, 2) = \mathbf{3}$

</details>

---

### Checkpoint Q7
**Alpha–Beta Pruning Trace (NAT)** • *Source: Page 7 (Q6 & Q7 box)* • *Card:* [Card 09](../card-09/README.md)

On the same game tree as [Checkpoint Q6](#checkpoint-q6) (Root MAX with MIN children $B(3, 12, 8)$ and $C(2, 4, 6)$, searched left-to-right):

Which leaves are pruned by **Alpha–Beta**, and what are $(\alpha, \beta)$ at the pruning step?

<details>
<summary>Reveal Answer</summary>

1. $B$ evaluates $3, 12, 8$ and returns $3$.
2. Root MAX sets $\alpha = 3, \beta = +\infty$ and enters $C$.
3. $C$ sees its first leaf `2` and sets $\beta = \min(+\infty, 2) = 2$.
4. Since **$\alpha = 3 \ge \beta = 2$**, **leaves `4` and `6` are pruned!**

</details>

---

### Checkpoint Q8
**Alpha–Beta Depth Advantage (NAT)** • *Source: Page 8* • *Card:* [Card 09](../card-09/README.md)

A game tree has uniform branching factor $b = 16$. In the same leaf-evaluation budget that plain Minimax needs to reach depth $m = 4$, what depth can **Alpha–Beta** reach under optimal move ordering?

<details>
<summary>Reveal Answer</summary>

- Plain Minimax visits $b^m = 16^4$ leaves.
- Optimal Alpha–Beta visits $O(b^{m'/2}) = 16^{m'/2}$ leaves.
- Setting $m'/2 = 4$ gives depth **$m' = 8$** (doubles searchable depth).

</details>

---

## Module 4 — Propositional Logic (`Q9`–`Q11`)

*Note: Checkpoints Q9 and Q10 appeared together in a single box on Page 9 of the PDF and are separated here for direct linking.*

### Checkpoint Q9
**Sentence Classification / Entailment (MCQ/SHORT)** • *Source: Page 9 (Q9 & Q10 box)* • *Card:* [Card 11](../card-11/README.md)

Classify $(P \to Q) \leftrightarrow (\neg Q \to \neg P)$ as **valid**, **satisfiable**, or **unsatisfiable**.

<details>
<summary>Reveal Answer</summary>

It is the **contrapositive equivalence** — true in all 4 truth assignments (models). Therefore it is **Valid (Tautology)** (and therefore also satisfiable).

</details>

---

### Checkpoint Q10
**CNF Conversion (SHORT)** • *Source: Page 9 (Q9 & Q10 box)* • *Card:* [Card 12](../card-12/README.md)

Convert $\neg(P \land (Q \to R))$ into **Conjunctive Normal Form (CNF)**.

<details>
<summary>Reveal Answer</summary>

$$\begin{aligned}
\neg(P \land (Q \to R)) &\equiv \neg(P \land (\neg Q \lor R)) && \text{(eliminate } \to \text{)} \\
&\equiv \neg P \lor \neg(\neg Q \lor R) && \text{(De Morgan)} \\
&\equiv \neg P \lor (Q \land \neg R) && \text{(De Morgan + double negation)} \\
&\equiv (\neg P \lor Q) \land (\neg P \lor \neg R) && \text{(distribute } \lor \text{ over } \land \text{)}
\end{aligned}$$

</details>

---

### Checkpoint Q11
**Resolution Refutation Proof (SHORT)** • *Source: Page 9* • *Card:* [Card 13](../card-13/README.md)

Given $KB = \{A \lor B,\; \neg A \lor C,\; \neg B \lor C\}$, show step-by-step how **Resolution Refutation** proves $KB \models C$.

<details>
<summary>Reveal Answer</summary>

Add the negated query **$\neg C$** to the clause set:
1. Resolve $(\neg A \lor C)$ with $\neg C \implies \neg A$.
2. Resolve $(\neg B \lor C)$ with $\neg C \implies \neg B$.
3. Resolve $(A \lor B)$ with $\neg A \implies B$.
4. Resolve $B$ with $\neg B \implies \square$ (empty clause / contradiction).

Therefore $KB \land \neg C$ is unsatisfiable, so **$KB \models C$**!

</details>

---

## Module 5 — First-Order (Predicate) Logic (`Q12`–`Q13`)

### Checkpoint Q12
**FOL Translation & Quantifier Order (MCQ)** • *Source: Page 11* • *Card:* [Card 14](../card-14/README.md)

- **(i)** Distinguish $\forall x \, \exists y \, \text{Loves}(x, y)$ from $\exists y \, \forall x \, \text{Loves}(x, y)$.
- **(ii)** Write the FOL translation of *"Every student who studies passes."*

<details>
<summary>Reveal Answer</summary>

- **(i)**
  - $\forall x \, \exists y \, \text{Loves}(x, y)$: *"Everyone loves someone (possibly different people)."*
  - $\exists y \, \forall x \, \text{Loves}(x, y)$: *"There is one specific person whom everyone loves."*
- **(ii)** $\forall x \, \big((\text{Student}(x) \land \text{Studies}(x)) \to \text{Passes}(x)\big)$ *(never use $\land$ as the main connective under $\forall$)*.

</details>

---

### Checkpoint Q13
**Unification & Occurs Check (SHORT)** • *Source: Page 11* • *Card:* [Card 15](../card-15/README.md)

Find the **MGU** (or state why unification fails) for:
- **(i)** $P(x, f(y))$ and $P(a, f(g(z)))$
- **(ii)** $Q(x, f(x))$ and $Q(y, y)$

*(Here $a$ is a constant; $x, y, z$ are variables.)*

<details>
<summary>Reveal Answer</summary>

- **(i)** **MGU = $\{x / a,\; y / g(z)\}$.**
- **(ii)** **Fails (not unifiable)** — binding $x / y$ requires unifying $y$ with $f(y)$, which violates the **Occurs Check** (a variable cannot unify with a compound term containing itself).

</details>

---

## Module 6 — Reasoning Under Uncertainty (`Q14`–`Q16`)

### Checkpoint Q14
**BN Factorization & Parameter Counting (NAT)** • *Source: Page 14* • *Card:* [Card 17](../card-17/README.md)

A 4-node binary Bayesian Network has edges $A \to C$, $B \to C$, $C \to D$.
- **(i)** Write the joint factorization.
- **(ii)** How many independent CPT parameters does the BN need vs a full joint table?

<details>
<summary>Reveal Answer</summary>

- **(i)** $P(A, B, C, D) = P(A)\, P(B)\, P(C \mid A, B)\, P(D \mid C)$.
- **(ii)** CPT counts:
  - $A$: $2^0 = 1$
  - $B$: $2^0 = 1$
  - $C$: $2^2 = 4$
  - $D$: $2^1 = 2$
  - **Total = $1 + 1 + 4 + 2 = 8$ parameters** (vs $2^4 - 1 = 15$ for the full joint table).

</details>

---

### Checkpoint Q15
**d-Separation & Markov Blanket (MCQ/SHORT)** • *Source: Page 14* • *Cards:* [Card 18](../card-18/README.md), [Card 19](../card-19/README.md)

In the same BN ($A \to C$, $B \to C$, $C \to D$):
- **(i)** Is $A \perp B$ unconditionally?
- **(ii)** Is $A \perp B \mid D$?
- **(iii)** What is the Markov Blanket $\text{MB}(A)$?

<details>
<summary>Reveal Answer</summary>

- **(i)** **Yes** — path $A \to C \leftarrow B$ is a collider at $C$, and neither $C$ nor its descendant $D$ is observed.
- **(ii)** **No** — observing $D$ (a descendant of collider $C$) opens the collider (*Explaining Away*)!
- **(iii)** $\text{MB}(A) = \text{Pa}(A) \cup \text{Ch}(A) \cup \text{Co-Pa}(A) = \emptyset \cup \{C\} \cup \{B\} = \{B, C\}$.

</details>

---

### Checkpoint Q16
**Variable Elimination & Likelihood Weighting (NAT)** • *Source: Page 14* • *Cards:* [Card 20](../card-20/README.md), [Card 21](../card-21/README.md)

In BN $A \to B$ with $P(A=T) = 0.4$, $P(B=T \mid A=T) = 0.8$, $P(B=T \mid A=F) = 0.2$:
- **(i)** Compute $P(B=T)$ by eliminating $A$.
- **(ii)** Under **Likelihood Weighting** with evidence $B = T$, what weight $w$ is assigned to sample $(A = T, B = T)$?

<details>
<summary>Reveal Answer</summary>

- **(i)** $P(B=T) = \sum_a P(a)\,P(B=T \mid a) = (0.4)(0.8) + (0.6)(0.2) = 0.32 + 0.12 = \mathbf{0.44}$.
- **(ii)** Multiply only the evidence CPT: $w = P(B=T \mid A=T) = \mathbf{0.8}$.

</details>

---

Back to [All AI Cards](../README.md) • [AI Revision Bank (`q01`–`q60`)](../../../Pyqs/ai/README.md)
