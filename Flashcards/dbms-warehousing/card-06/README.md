# Card 06: Tuple Relational Calculus (TRC) & Safety

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M2 — Relational Algebra & Tuple Relational Calculus (TRC) |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q4](../checkpoints/README.md#checkpoint-q4) |
| **Cross-Subject Bridges** | Upstream: [Card 05](../card-05/README.md) (Division) • Downstream: [Card 09](../card-09/README.md) (SQL double `NOT EXISTS`), [AI — Cards 14–16](../../ai/README.md) (FOL, Skolemization & Resolution), [General Aptitude — Card 11](../../general-aptitude/card-11/README.md) (Syllogisms & Logic) |

## Front Prompt
How do you write existential, universal, and safe queries in Tuple Relational Calculus?

## Core Card Content
- **Form:** $\{\, t \mid P(t) \,\}$ where $t$ is the free tuple variable and auxiliary variables are bound by $\exists$ or $\forall$.
- **"Some" (Existential):**
  $$\{\, s \mid \text{Student}(s) \land \exists t\,(\text{Takes}(t) \land t.\text{sid} = s.\text{sid} \land t.\text{cid} = \text{'A'}) \,\}$$
- **"All" (Guarded Universal / Double Negation):**
  $$\{\, s \mid \text{Student}(s) \land \neg \exists r\,(\text{Required}(r) \land \neg \exists t\,(\text{Takes}(t) \land t.\text{sid} = s.\text{sid} \land t.\text{cid} = r.\text{cid})) \,\}$$
- **Safety:** Every returned tuple component must come from the finite domain of database relations and query constants ($\text{dom}(P)$).

> **Exam Trap:** $\{\, t \mid \neg \text{Student}(t) \,\}$ is unsafe (infinite domain). Always guard $\forall r$ with implication: $\forall r\,(\text{Required}(r) \Rightarrow \exists t\,(\dots))$.

## Deeper Explanation
- **Declarative vs. procedural:** Relational algebra specifies *how* to compute a query (sequence of operators); TRC specifies *what* properties the answer tuples must satisfy. **Safe** TRC has the exact same expressive power as basic relational algebra (Codd's Theorem).
- **Converting $\forall$ to double $\neg\exists$:** Recall the first-order logic equivalence:
  $$\forall r\,(A(r) \Rightarrow B(r)) \equiv \forall r\,(\neg A(r) \lor B(r)) \equiv \neg\exists r\,(A(r) \land \neg B(r))$$
  In English: *"there does **not** exist a required course $r$ for which there does **not** exist a matching enrolment $t$."* This maps 1-to-1 to SQL's double `NOT EXISTS`!
- **Why guarding $\forall r$ with $\Rightarrow$ (not $\land$) matters:** Writing $\forall r\,(\text{Required}(r) \land \dots)$ demands that *every tuple in the universe* be in `Required`, which is always false! You must restrict the quantifier using implication ($\Rightarrow$).
- **Domain independence:** A query is unsafe if changing the underlying infinite universe (e.g., all possible strings/integers) changes the query result—even when the database tables themselves stay fixed.

## Simple Worked Example
Verify the double-negation TRC condition for student `s` on `Required = {(C1), (C2)}`:
- Suppose `s = 1` took `{C1, C2}`: Is there any $r \in \text{Required}$ with no matching `Takes` tuple? No → inner $\exists r$ is `FALSE` → outer $\neg$ is **`TRUE`** (`s = 1` returned).
- Suppose `s = 2` took `{C1}`: Pick $r = C2 \in \text{Required}$. No matching `Takes` tuple exists → inner condition is `TRUE` → $\exists r$ is `TRUE` → outer $\neg$ is **`FALSE`** (`s = 2` excluded).
- Suppose `Required = ∅`: Can we pick any $r \in \text{Required}$? No → $\exists r$ is `FALSE` → outer $\neg$ is **`TRUE`** (every student returned by vacuous truth).

## Practice & Cross-Links
- **Checkpoints:** [Q4](../checkpoints/README.md#checkpoint-q4)
- **Related PYQs:** [Q11](../../../Pyqs/dbms-warehousing/q11/README.md), [Q13](../../../Pyqs/dbms-warehousing/q13/README.md), [Q14](../../../Pyqs/dbms-warehousing/q14/README.md)
- **Navigation:** [← Previous](../card-05/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-07/README.md)
