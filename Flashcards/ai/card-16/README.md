# Card 16: FOL to CNF Conversion, Skolemization & FOL Resolution

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M5 — First-Order (Predicate) Logic |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 11 *(step numbering normalized cleanly from PDF OCR to `1.`–`6.`)* |
| **Related Checkpoint(s)** | — *(see [Checkpoint Q12](../checkpoints/README.md#checkpoint-q12) & [Q13](../checkpoints/README.md#checkpoint-q13) for FOL & Unification)* |
| **Cross-Subject Bridges** | Upstream: [DBMS Card 06 (`dbms-warehousing`)](../../dbms-warehousing/card-06/README.md) (Quantifiers & Negation) |

## Front Prompt
List the **6 steps** to convert FOL to CNF, explain **Skolem constants vs Skolem functions**, and state **FOL decidability**.

## Core Card Content
**Why it works:** To run Resolution in FOL, we eliminate all quantifiers! Dropping $\forall$ is easy (variables are implicitly universal), while eliminating $\exists$ replaces the existential variable with a brand-new name (**Skolemization**) that depends on all enclosing $\forall$ variables.

1. **Eliminate $\leftrightarrow$ and $\to$.**
2. **Move $\neg$ inward** (De Morgan + quantifier negation).
3. **Standardize variables apart** (give each quantifier a unique variable name).
4. **Skolemize $\exists$:**
   - If $\exists y$ is **NOT** inside any $\forall$, replace $y$ with a **new Skolem constant** $C$ (e.g., $\exists y \, \text{Cat}(y) \to \text{Cat}(C_1)$).
   - If $\exists y$ **IS** inside $\forall x_1 \dots \forall x_k$, replace $y$ with a **new Skolem function** $f(x_1, \dots, x_k)$ (e.g., $\forall x \, \exists y \, \text{Mother}(y, x) \to \forall x \, \text{Mother}(M(x), x)$).
5. **Drop all $\forall$ quantifiers.**
6. **Distribute $\lor$ over $\land$** to get CNF clauses.

- **Semi-Decidability (Gödel & Church):** FOL Resolution Refutation is **sound and refutation-complete**:
  - If **$KB \models \alpha$**, it is guaranteed to find $\square$ in finite time.
  - If **$KB \not\models \alpha$**, it may **loop forever** (entailment in FOL is **semi-decidable**, whereas Propositional Logic is **decidable**).

> **Exam Trap:** Skolemization does **not** preserve strict logical equivalence, **but it preserves satisfiability** (equisatisfiability) — which is all Resolution Refutation needs!

## Deeper Explanation
1. **Why step 3 (Standardizing Apart) must happen BEFORE step 4 (Skolemization):** Consider $(\exists x \, P(x)) \land (\exists x \, Q(x))$. If you fail to rename the second $x$ to $y$, you might mistakenly replace both with the *same* Skolem constant $C_1$ (forcing the same object to satisfy both $P$ and $Q$!). After standardizing apart to $(\exists x \, P(x)) \land (\exists y \, Q(y))$, Skolemization cleanly gives $P(C_1) \land Q(C_2)$.
2. **Common Skolemization trap:** Putting $\forall x \, \exists y \, R(x, y)$ into CNF using a *constant* $c$ gives $R(x, c)$ — which wrongly says *one single object $c$* works for every $x$! You **must** use a fresh **Skolem function** $f(x)$, giving $R(x, f(x))$ (see [Q34](../../../Pyqs/ai/q34/README.md)).
3. **Why different clauses are standardized apart during Resolution too:** After dropping $\forall$, two clauses like $\neg P(x) \lor Q(x)$ and $P(x)$ have *independently* quantified variables — rename one to $P(y)$ before unifying!
4. **Decidability contrast:**
   - **Propositional Logic:** Decidable (finite truth tables / terminating resolution).
   - **First-Order Logic:** Semi-decidable (terminates with "Yes" if entailed; may run forever if not entailed, because the Herbrand universe with function symbols is infinite!).

## Simple Worked Example
Convert *"Everyone who loves all animals is loved by someone"* into FOL CNF:
$$\forall x \, \Big[\forall y \, (\text{Animal}(y) \to \text{Loves}(x, y)) \;\to\; \exists z \, \text{Loves}(z, x)\Big]$$

1. **Eliminate $\to$:**
   $$\forall x \, \Big[\neg \forall y \, (\neg \text{Animal}(y) \lor \text{Loves}(x, y)) \;\lor\; \exists z \, \text{Loves}(z, x)\Big]$$
2. **Move $\neg$ inward:**
   $$\forall x \, \Big[\exists y \, (\text{Animal}(y) \land \neg \text{Loves}(x, y)) \;\lor\; \exists z \, \text{Loves}(z, x)\Big]$$
3. **Standardize variables apart:** Already distinct ($x, y, z$).
4. **Skolemize $\exists y$ and $\exists z$** (both sit inside $\forall x$!):
   - Replace $y$ with $F(x)$ and $z$ with $G(x)$:
   $$\forall x \, \Big[(\text{Animal}(F(x)) \land \neg \text{Loves}(x, F(x))) \;\lor\; \text{Loves}(G(x), x)\Big]$$
5. **Drop $\forall x$:**
   $$(\text{Animal}(F(x)) \land \neg \text{Loves}(x, F(x))) \;\lor\; \text{Loves}(G(x), x)$$
6. **Distribute $\lor$ over $\land$:**
   - Clause 1: $\text{Animal}(F(x)) \lor \text{Loves}(G(x), x)$
   - Clause 2: $\neg \text{Loves}(x, F(x)) \lor \text{Loves}(G(x), x)$

## Practice & Cross-Links
- **Checkpoints:** *(Related FOL & Unification checkpoints: [Q12](../checkpoints/README.md#checkpoint-q12), [Q13](../checkpoints/README.md#checkpoint-q13))*
- **Related PYQs:** [Q34](../../../Pyqs/ai/q34/README.md), [Q30](../../../Pyqs/ai/q30/README.md), [Q31](../../../Pyqs/ai/q31/README.md), [Q33](../../../Pyqs/ai/q33/README.md)
- **Navigation:** [← Previous](../card-15/README.md) • [All AI Cards](../README.md) • [Next →](../card-17/README.md)
