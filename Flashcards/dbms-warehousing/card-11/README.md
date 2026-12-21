# Card 11: Normal Forms Hierarchy (1NF → BCNF → 4NF)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M4 — Functional Dependencies, Normal Forms & Decompositions |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7), [Checkpoint Q8](../checkpoints/README.md#checkpoint-q8) |
| **Cross-Subject Bridges** | Upstream: [Card 02](../card-02/README.md) (Keys & Prime), [Card 10](../card-10/README.md) (Closure) • Downstream: [Card 12](../card-12/README.md) (Decomposition) |

## Front Prompt
State the exact formal test for 1NF, 2NF, 3NF, BCNF, and 4NF (every nontrivial FD $X \to A$ in $F^+$).

## Core Card Content
| Form | Formal Requirement (for nontrivial $X \to A$) | What It Eliminates |
| :--- | :--- | :--- |
| **1NF** | All attribute domains are atomic (indivisible). | Repeating groups / nested sets |
| **2NF** | 1NF + no non-prime $A$ depends on a proper subset of **any** CK. | Partial dependencies |
| **3NF** | For every nontrivial $X \to A$: $X$ is a superkey **OR** $A$ is prime. | Transitive deps on non-prime |
| **BCNF** | For every nontrivial $X \to A$: $X$ is a superkey. | All FD-driven redundancy |
| **4NF** | For every nontrivial MVD $X \twoheadrightarrow Y$: $X$ is a superkey. | Independent multivalued combos |

> **Exam Trap:** Test 2NF/3NF against **all** candidate keys, not just one primary key. Every binary relation (2 attributes) is automatically in BCNF.

## Deeper Explanation
- **Strict nesting:** $\text{4NF} \subset \text{BCNF} \subset \text{3NF} \subset \text{2NF} \subset \text{1NF}$.
- **Only need to check $F$ (not full $F^+$) for 3NF and BCNF!**
  - Wait—careful: to test whether a relation $R$ is in BCNF/3NF using a cover $F$, you can check every nontrivial FD $X \to A$ in $F$. *(Be careful when projecting onto a decomposed sub-relation $R_i$: then you must check the **closure** projection $F_i$, not just the subset of $F$ whose attributes lie in $R_i$!)*
- **Guaranteed shortcuts:**
  - If **every CK has size 1** (single-attribute CKs only): No CK has a proper nonempty subset, so the relation is **automatically in 2NF** (though *not* necessarily 3NF—non-prime $\to$ non-prime can still exist!).
  - If **every attribute is prime**: No non-prime attributes exist, so the relation is **automatically in 3NF** (though *not* necessarily BCNF—e.g., $R(A, B, C)$ with $AB \to C, C \to B$!).
  - **2 attributes** $R(A, B)$: Only nontrivial FDs are $A \to B$ and $B \to A$; in either case the LHS is a superkey → **always BCNF**.
- **Equivalent 3NF phrasing:** Eliminates partial dependencies *and* transitive dependencies of non-prime attributes on candidate keys.

## Simple Worked Example
Test $R(A, B, C, D)$ with $F = \{A \to B,\; B \to C,\; C \to D\}$:
- Mandatory attribute: $A$ (never on RHS). $A^+ = ABCD \implies$ unique CK is **`{A}`**.
- Prime attributes: $\{A\}$. Non-prime: $\{B, C, D\}$.
- **1NF:** Assumed atomic. ✓
- **2NF:** Single-attribute CK `{A}` → no partial dependencies possible. ✓
- **3NF:** Check $B \to C$: $B$ is **not** a superkey and $C$ is **not** prime → **violates 3NF!** ✗
- **Highest normal form:** **2NF** (transitive dependency $A \to B \to C$ violates 3NF).

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7), [Q8](../checkpoints/README.md#checkpoint-q8)
- **Related PYQs:** [Q29](../../../Pyqs/dbms-warehousing/q29/README.md), [Q30](../../../Pyqs/dbms-warehousing/q30/README.md), [Q31](../../../Pyqs/dbms-warehousing/q31/README.md)
- **Navigation:** [← Previous](../card-10/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-12/README.md)
