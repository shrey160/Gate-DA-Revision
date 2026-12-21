# Card 15: Unification, Most General Unifier (MGU) & Occurs Check

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M5 — First-Order (Predicate) Logic |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | [Checkpoint Q13](../checkpoints/README.md#checkpoint-q13) |
| **Cross-Subject Bridges** | Upstream: [Python & DSA Deck](../../python-dsa/README.md) (Recursive Tree/AST Matching) |

## Front Prompt
How does **Unification** match two FOL expressions, what is the **MGU**, and why is the **Occurs Check** essential?

## Core Card Content
**Why it works:** To apply Modus Ponens or Resolution in FOL without instantiating variables with every object in an infinite domain, **Unification** finds the minimal variable substitution $\theta$ that makes two predicates syntactically identical ($p\theta = q\theta$).

- **Definition:** $\text{Unify}(p, q) = \theta$ where $\text{Subst}(\theta, p) = \text{Subst}(\theta, q)$.
- **MGU (Most General Unifier):** The least-committing unifier — all other unifiers are instances of it (obtained by composing $\theta$ with an extra substitution).
- **Rules of matching:**
  - **Constants** match only identical constants.
  - **Functions/predicates** match only with the **same name & arity** (number of arguments).
  - A **variable $x$** can bind to any term $t$ (constant, variable, or function term) **that does not contain $x$**.
- **Standardizing Apart:** Before unifying two clauses, rename variables so they share **no** variable names (e.g., $P(x)$ and $Q(x)$ → rename second to $Q(x_1)$) to avoid false clashes!
- **Occurs Check:** Rejects binding $x / f(x)$ because no finite term can equal a compound term containing itself (skipping it makes inference **unsound**!).

> **Exam Trap:** Remember that a **constant** (like `John`) can **never** be substituted — only **variables** can be substituted! Also, unifying $P(x, y)$ and $P(y, z)$ yields MGU $\{x/z,\; y/z\}$ (or $\{y/x,\; z/x\}$), **not** $\{x/a,\; y/a,\; z/a\}$ (which is overly specific).

## Deeper Explanation
1. **Substitutions apply simultaneously & consistently:** Once you bind $x \mapsto t$, apply $\{x/t\}$ to all *remaining* arguments of both expressions before continuing left-to-right! Forgetting to propagate earlier bindings is the #1 manual trace mistake.
2. **MGU uniqueness:** An MGU is unique up to variable renaming (e.g., $\{x/y\}$ and $\{y/x\}$ are both MGUs of $P(x)$ and $P(y)$).
3. **Why skipping the Occurs Check causes unsoundness:** Imagine a clause stating $\forall x \, \text{Less}(x, s(x))$ (*"every number is less than its successor"*). Without the occurs check, unifying $\text{Less}(x, s(x))$ with $\text{Less}(y, y)$ succeeds with $x = s(x)$, letting you wrongly "prove" $\exists y \, \text{Less}(y, y)$ (*"some number is less than itself"*)!
4. **Why unifying $x$ with $f(x)$ fails:** Expanding the equation $x = f(x)$ yields the infinite term $f(f(f(\dots)))$, which is illegal in standard finite-term FOL.

## Simple Worked Example
Find the MGU of **$\text{Knows}(x,\; f(y),\; x)$** and **$\text{Knows}(g(z),\; f(a),\; w)$** *(constants: $a$; variables: $x, y, z, w$)*:

1. Predicates match: `Knows` (arity 3) = `Knows` (arity 3). Start $\theta = \{\}$.
2. Arg 1: `x` vs `g(z)` → $x \notin \text{vars}(g(z))$ → bind **`x / g(z)`**.
   - Substitute into remaining args: `(f(y), g(z))` vs `(f(a), w)`.
3. Arg 2: `f(y)` vs `f(a)` → same function `f` (arity 1) → match `y` vs `a` → bind **`y / a`**.
4. Arg 3: `g(z)` vs `w` → $w \notin \text{vars}(g(z))$ → bind **`w / g(z)`**.

**MGU:** $\theta = \{x / g(z),\; y / a,\; w / g(z)\}$.
Check: Both become $\text{Knows}(g(z),\; f(a),\; g(z))$!

*(Now test failure:* $\text{Knows}(x, g(x))$ vs $\text{Knows}(y, y)$ → Arg 1 binds $x / y$; Arg 2 asks to unify $g(y)$ with $y$ → **FAILS Occurs Check** since $y \in \text{vars}(g(y))$!)*

## Practice & Cross-Links
- **Checkpoints:** [Q13](../checkpoints/README.md#checkpoint-q13)
- **Related PYQs:** [Q32](../../../Pyqs/ai/q32/README.md), [Q33](../../../Pyqs/ai/q33/README.md), [Q34](../../../Pyqs/ai/q34/README.md)
- **Navigation:** [← Previous](../card-14/README.md) • [All AI Cards](../README.md) • [Next →](../card-16/README.md)
