# Card 12: Lossless Join & Dependency Preservation

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M4 — Functional Dependencies, Normal Forms & Decompositions |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q8](../checkpoints/README.md#checkpoint-q8) |
| **Cross-Subject Bridges** | Upstream: [Card 10](../card-10/README.md) (Minimal Cover), [Card 11](../card-11/README.md) (Normal Forms) |

## Front Prompt
How do you verify lossless join and dependency preservation, and what is the 3NF vs BCNF tradeoff?

## Core Card Content
- **Binary Lossless Test ($R \to R_1, R_2$):** Lossless iff:
  $$(R_1 \cap R_2) \to R_1 \quad \text{OR} \quad (R_1 \cap R_2) \to R_2 \quad \text{holds in } F^+$$
- **Dependency Preservation:** $(F_1 \cup F_2 \cup \dots \cup F_k)^+ = F^+$, where $F_i$ is the projection of $F^+$ onto $R_i$.
- **3NF Synthesis:** Always guarantees **both** lossless join and dependency preservation (create a table per minimal-cover FD; add a CK table if no table contains a CK).
- **BCNF Decomposition:** Always guarantees **lossless join** (split violating $X \to Y$ into $X \cup Y$ and $R - (Y - X)$), but **may lose dependency preservation**.

> **Exam Trap:** Lossless join and dependency preservation are independent. Never apply the binary test blindly to 3+ tables — use sequential binary splits or the Chase algorithm.

## Deeper Explanation
- **Meaning of "lossless" vs "lossy":** Joining decomposed projections *always* contains every original tuple ($R \subseteq R_1 \bowtie R_2$). "Lossy" means the join creates **extra spurious tuples**—you *lose* information about which values originally belonged together!
- **Equivalence of the binary test:** $(R_1 \cap R_2)^+$ must contain **either** all of $R_1$ **or** all of $R_2$ (i.e., the common attributes form a superkey of at least one of the two tables).
- **Fast polynomial test for dependency preservation (without computing $F^+$):** For each FD $X \to Y \in F$, initialize `result = X`, then repeatedly replace `result` with `result ∪ ((result ∩ R_i)+ ∩ R_i)` across every $R_i$ until no change. The FD is preserved iff $Y \subseteq \text{result}$.
- **Notice the 4 combinations are all possible:** A decomposition can be (lossless & FD-preserving), (lossless & not FD-preserving), (lossy & FD-preserving — e.g., $R(A,B,C)$ with $A \to B$ split into $R_1(A,B), R_2(B,C)$), or (lossy & not FD-preserving).
- **3NF vs BCNF summary:** If you want *zero* FD redundancy and can afford cross-table constraints (joins/triggers), choose BCNF. If you want local single-table FD enforcement with lossless join guaranteed, choose 3NF synthesis.

## Simple Worked Example
Take $R(A, B, C)$ with $F = \{A \to B\}$:
- **Split 1:** $R_1(A, B),\; R_2(A, C)$.
  - $R_1 \cap R_2 = \{A\}$. Compute $A^+ = \{A, B\} \supseteq R_1$ → **Lossless!**
  - FD $A \to B$ lies wholly inside $R_1$ → **Dependency-preserving!**
- **Split 2:** $R_1(A, B),\; R_2(B, C)$.
  - $R_1 \cap R_2 = \{B\}$. Compute $B^+ = \{B\}$ (neither $R_1$ nor $R_2$) → **Lossy!** (Spurious tuples appear when two rows share $B$.)
  - FD $A \to B$ still lies inside $R_1$ → **Dependency-preserving!** *(Proves preservation and losslessness are independent!)*

## Practice & Cross-Links
- **Checkpoints:** [Q8](../checkpoints/README.md#checkpoint-q8)
- **Related PYQs:** [Q31](../../../Pyqs/dbms-warehousing/q31/README.md), [Q32](../../../Pyqs/dbms-warehousing/q32/README.md), [Q33](../../../Pyqs/dbms-warehousing/q33/README.md), [Q34](../../../Pyqs/dbms-warehousing/q34/README.md)
- **Navigation:** [← Previous](../card-11/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-13/README.md)
