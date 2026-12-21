# Card 14: FOL Quantifiers, Negation & Translation Rules

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M5 — First-Order (Predicate) Logic |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | [Checkpoint Q12](../checkpoints/README.md#checkpoint-q12) |
| **Cross-Subject Bridges** | Upstream: [DBMS Card 06 (`dbms-warehousing`)](../../dbms-warehousing/card-06/README.md) (Tuple Relational Calculus `¬∃r ¬∃t`) • Downstream: [General Aptitude Card 11 (`general-aptitude`)](../../general-aptitude/card-11/README.md) (Syllogisms & Logic) |

## Front Prompt
State the **quantifier negation laws**, the critical **$\forall / \exists$ connective pairing rules**, and why **quantifier order** matters.

## Core Card Content
**Why it works:** Propositional logic cannot say *"all humans are mortal"* without listing every human separately. **First-Order Logic (FOL)** introduces **objects**, **predicates** (relations), **functions**, and **quantifiers** ($\forall$ *"for all"*, $\exists$ *"there exists"*) over a **domain of discourse**.

- **Quantifier De Morgan:**
  $$\neg \forall x \, P(x) \equiv \exists x \, \neg P(x) \qquad | \qquad \neg \exists x \, P(x) \equiv \forall x \, \neg P(x)$$
- **Golden Pairing Rule:**
  - **$\forall$ pairs with $\to$:** $\forall x \, (P(x) \to Q(x))$
  - **$\exists$ pairs with $\land$:** $\exists x \, (P(x) \land Q(x))$
- **Why $\forall x \, (P(x) \land Q(x))$ is almost always wrong:** Saying *"every object in the universe is a student AND smart"* asserts that rocks and chairs are students!
- **Why $\exists x \, (P(x) \to Q(x))$ is almost always wrong:** If even one non-student exists (making $P(x) = \text{False}$), the implication becomes **vacuously True** even if zero students are smart!
- **Quantifier order:** $\forall x \, \forall y$ commutes and $\exists x \, \exists y$ commutes, **but** $\exists y \, \forall x \, R(x, y)$ strictly entails $\forall x \, \exists y \, R(x, y)$ (**NOT vice versa!**).

> **Exam Trap:** Remember $\forall x \, (P(x) \land Q(x)) \equiv (\forall x \, P(x)) \land (\forall x \, Q(x))$ and $\exists x \, (P(x) \lor Q(x)) \equiv (\exists x \, P(x)) \lor (\exists x \, Q(x))$, **but $\forall$ does NOT distribute over $\lor$ and $\exists$ does NOT distribute over $\land$!**

## Deeper Explanation
1. **Vacuous truth in FOL:** Under standard nonempty-domain FOL semantics, $\forall x \, (\text{Student}(x) \to P(x))$ evaluates to **True** if there are *zero* students in the domain, because the antecedent $\text{Student}(x)$ is False for every object!
2. **No Unique-Name Assumption (UNA) by default:** Two distinct constant symbols like `Alice` and `Bob` need *not* refer to different domain objects unless you explicitly state `Alice ≠ Bob` (equality predicate).
3. **Why $\forall$ does not distribute over $\lor$:** Think of the domain of integers: *"Every integer is even OR odd"* ($\forall x \, (\text{Even}(x) \lor \text{Odd}(x))$) is **True**, whereas *"Every integer is even, OR every integer is odd"* ($(\forall x \, \text{Even}(x)) \lor (\forall x \, \text{Odd}(x))$) is **False**!
4. **Why $\exists$ does not distribute over $\land$:** *"There exists an integer that is even AND odd"* ($\exists x \, (\text{Even}(x) \land \text{Odd}(x))$) is **False**, whereas *"Some integer is even, AND some integer is odd"* ($(\exists x \, \text{Even}(x)) \land (\exists x \, \text{Odd}(x))$) is **True**!
5. **Chained negation rule:** Flip every quantifier and negate the matrix, e.g.:
   $$\neg(\forall x \, \exists y \, R(x, y)) \equiv \exists x \, \forall y \, \neg R(x, y).$$

## Simple Worked Example
Take domain $D = \{a, b\}$ and predicate $R = \{(a, a),\; (b, b)\}$ (i.e., $R(x, y)$ means $x = y$).

- **Evaluate $\forall x \, \exists y \, R(x, y)$:**
  - For $x = a$, pick $y = a$ → $R(a, a)$ is **True**.
  - For $x = b$, pick $y = b$ → $R(b, b)$ is **True**.
  - Overall: **TRUE** (each $x$ gets its own witness $y$).
- **Evaluate $\exists y \, \forall x \, R(x, y)$:**
  - Try $y = a$: requires $R(a, a)$ AND $R(b, a)$ — but $R(b, a)$ is **False**.
  - Try $y = b$: requires $R(a, b)$ AND $R(b, b)$ — but $R(a, b)$ is **False**.
  - Overall: **FALSE** (0 elements serve as a single common witness!).

This concrete 2-element counterexample proves $\forall x \, \exists y \, R(x, y) \not\models \exists y \, \forall x \, R(x, y)$.

## Practice & Cross-Links
- **Checkpoints:** [Q12](../checkpoints/README.md#checkpoint-q12)
- **Related PYQs:** [Q28](../../../Pyqs/ai/q28/README.md), [Q29](../../../Pyqs/ai/q29/README.md), [Q30](../../../Pyqs/ai/q30/README.md), [Q31](../../../Pyqs/ai/q31/README.md)
- **Navigation:** [← Previous](../card-13/README.md) • [All AI Cards](../README.md) • [Next →](../card-15/README.md)
