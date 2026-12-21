# Card 01: ER-to-Relational Mapping

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M1 — ER Model, Relational Model, Keys & Integrity Constraints |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | [Checkpoint Q1](../checkpoints/README.md#checkpoint-q1) |
| **Cross-Subject Bridges** | Downstream: [Card 02](../card-02/README.md) (Keys), [Card 03](../card-03/README.md) (FK Actions), [Card 21](../card-21/README.md) (Fact/Dimension schema design) |

## Front Prompt
How do strong/weak entities, 1:1, 1:N, M:N relationships, and multivalued attributes map to tables?

## Core Card Content
- **Strong entity:** Own table with PK and all simple attributes (flatten composite attributes into parts; skip derived attributes).
- **Weak entity:** Own table with `PK = (Owner_PK, Partial_Key)` + FK referencing Owner with `ON DELETE CASCADE`.
- **1:N relationship:** Place 1-side PK as FK on the N-side; add `NOT NULL` on FK if N-side participation is total.
- **1:1 relationship:** Place `UNIQUE` FK on either side (prefer total-participation side with `NOT NULL`); or merge if both sides are total.
- **M:N relationship:** Separate bridge table with both FKs + relationship attributes; PK is the pair (add `semester` / `attempt` if repeats allowed).
- **Multivalued attribute:** Separate table `Phone(sid FK, number)` with composite `PK (sid, number)`.

> **Exam Trap:** Minimum participation (total vs partial) and maximum cardinality (1:N vs M:N) are independent. A ternary relationship generally cannot be replaced by three binary relationships without losing constraints.

## Deeper Explanation
ER-to-relational mapping converts conceptual diagrams into flat tables without introducing unnecessary `NULL`s or redundancy:
- **Why FK goes on the N-side in 1:N:** Putting the N-side keys in the 1-side table would require a repeating list of keys, violating First Normal Form (1NF). Placing the 1-side PK on the N-side guarantees each row holds a single atomic FK value.
- **Why `UNIQUE` matters in 1:1, not 1:N:** Adding `UNIQUE` to an FK restricts each parent row to at most one child row. On a 1:N relationship, adding `UNIQUE` accidentally collapses it to 1:1.
- **Weak entities cannot exist independently:** Their partial key (discriminator) is only unique *within* a single owner instance, so their table's PK must combine the owner's PK and the partial key.
- **Ternary vs. three binary relationships:** Three pairwise tables $(A, B)$, $(B, C)$, $(A, C)$ can recombine via natural join to generate spurious triples $(a, b, c)$ that never participated together in the original ternary relationship.
- **Total participation on the 1-side:** An FK on the N-side enforces *at most* / *at least* on the N-side (`NOT NULL`), **never** that every row on the 1-side has a matching child row!

## Simple Worked Example
Suppose a clinic models:
- `Patient(pid, name)` — strong entity (may have multiple `allergies`, a multivalued attribute).
- `Doctor(did, specialty)` — strong entity.
- `Visit(visit_no, date, fee)` — weak entity owned by `Patient`, where `visit_no` restarts at `1` for each patient.
- `Treats` — M:N between `Doctor` and `Patient`, where a doctor may treat the same patient multiple times across different `visit_date`s.

**Mapped tables (5 relations):**
1. `Patient(pid PK, name)`
2. `PatientAllergy(pid FK → Patient, allergy, PK(pid, allergy))`
3. `Doctor(did PK, specialty)`
4. `Visit(pid FK → Patient ON DELETE CASCADE, visit_no, date, fee, PK(pid, visit_no))`
5. `Treats(did FK → Doctor, pid FK → Patient, visit_date, PK(did, pid, visit_date))`

*(Total = 5 relations: `visit_date` is required in `Treats`'s PK because repeats are allowed, and `PatientAllergy` prevents nested sets.)*

## Practice & Cross-Links
- **Checkpoints:** [Q1](../checkpoints/README.md#checkpoint-q1)
- **Related PYQs:** [Q01](../../../Pyqs/dbms-warehousing/q01/README.md), [Q02](../../../Pyqs/dbms-warehousing/q02/README.md), [Q03](../../../Pyqs/dbms-warehousing/q03/README.md), [Q04](../../../Pyqs/dbms-warehousing/q04/README.md)
- **Navigation:** [All DBMS Cards](../README.md) • [Next →](../card-02/README.md)
