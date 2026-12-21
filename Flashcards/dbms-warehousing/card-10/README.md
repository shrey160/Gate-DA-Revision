# Card 10: FDs, Attribute Closure & Minimal Cover

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M4 — Functional Dependencies, Normal Forms & Decompositions |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7) |
| **Cross-Subject Bridges** | Upstream: [Card 02](../card-02/README.md) (Candidate Keys) • Downstream: [Card 11](../card-11/README.md) (Normal Forms), [Card 12](../card-12/README.md) (3NF Synthesis & Preservation) |

## Front Prompt
How do you compute attribute closure $X^+$, find all candidate keys, and compute a minimal cover?

## Core Card Content
- **Armstrong's Axioms (sound & complete):**
  - Reflexivity: $Y \subseteq X \implies X \to Y$
  - Augmentation: $X \to Y \implies XZ \to YZ$
  - Transitivity: $X \to Y,\; Y \to Z \implies X \to Z$
- **Candidate Key Shortcut:** Attributes never on any RHS are mandatory in every CK. Start with mandatory set $M$: if $M^+ = R$, $M$ is the **unique** CK. Otherwise add attributes appearing on both sides and test minimality.
- **Minimal (Canonical) Cover (3 steps):**
  1. Split RHS to single attributes (decomposition).
  2. Remove extraneous LHS attributes: test if $(X - \{A\})^+$ still contains $B$.
  3. Remove redundant FDs: temporarily drop $X \to B$ and check if $B \in X^+$ under the remaining FDs.

> **Exam Trap:** Always temporarily remove an FD when testing if it is redundant; multiple equivalent minimal covers can exist.

## Deeper Explanation
- **Derived Armstrong rules (fast shortcuts):** Union ($X \to Y, X \to Z \Rightarrow X \to YZ$), Decomposition ($X \to YZ \Rightarrow X \to Y$), Pseudotransitivity ($X \to Y, WY \to Z \Rightarrow WX \to Z$).
- **FDs are NOT symmetric:** $A \to B$ does **not** imply $B \to A$.
- **Four-bucket attribute partition for finding all CKs:**
  - **L** (LHS only): Mandatory in *every* CK.
  - **N** (Neither LHS nor RHS): Mandatory in *every* CK!
  - **R** (RHS only): Never needed in any CK (once L ∪ N determines everything else, or if reachable from others).
  - **LR** (Both LHS and RHS): Test subsets combined with $M = L \cup N$ in increasing order of size, pruning supersets of found CKs.
- **Why step order matters in minimal cover:** Splitting RHS first ensures extraneous-LHS tests don't miss partial reductions; dropping redundant FDs *after* removing extraneous LHS attributes avoids re-running checks. (Technically, changing step order or FD processing order can yield a different—but equally valid—minimal cover!)
- **Note on checking extraneous LHS:** Testing if $A \in X$ is extraneous in $X \to B$ means checking whether $B \in (X - \{A\})^+$ using the *current* FD set $F$ (equivalent to checking $A \in (X - \{A\})^+$ as a sufficient—though not necessary—condition).

## Simple Worked Example
Find a minimal cover for $F = \{AB \to C,\; A \to B,\; B \to C,\; A \to C\}$:
1. **Singleton RHS:** Already singletons.
2. **Extraneous LHS:** In $AB \to C$, test removing $B$: compute $A^+ = \{A, B, C\}$ (contains $C$!). So $B$ is extraneous → replace $AB \to C$ with $A \to C$. Now $F = \{A \to C,\; A \to B,\; B \to C,\; A \to C\} = \{A \to B,\; B \to C,\; A \to C\}$.
3. **Redundant FDs:**
   - Drop $A \to C$: under $\{A \to B,\; B \to C\}$, $A^+ = \{A, B, C\} \ni C$ → **redundant!** Drop it.
   - Drop $A \to B$: under $\{B \to C\}$, $A^+ = \{A\} \not\ni B$ → keep.
   - Drop $B \to C$: under $\{A \to B\}$, $B^+ = \{B\} \not\ni C$ → keep.
- **Minimal Cover:** $F_c = \{A \to B,\; B \to C\}$.

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7)
- **Related PYQs:** [Q25](../../../Pyqs/dbms-warehousing/q25/README.md), [Q26](../../../Pyqs/dbms-warehousing/q26/README.md), [Q27](../../../Pyqs/dbms-warehousing/q27/README.md), [Q28](../../../Pyqs/dbms-warehousing/q28/README.md)
- **Navigation:** [← Previous](../card-09/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-11/README.md)
