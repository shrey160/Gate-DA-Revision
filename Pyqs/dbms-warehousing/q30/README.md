# Q30: Normal Forms — Partial Dependency & 2NF Violation (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q30` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 11 — Normal Forms Hierarchy (1NF → BCNF → 4NF)](../../../Flashcards/dbms-warehousing/card-11/README.md) |

## Question
`Enrol(sid, cid, sname, grade)` has the only candidate key `(sid, cid)`, and `sid -> sname`. All attributes are atomic. Which is the earliest listed normal form it violates?

- **A.** 1NF
- **B.** 2NF
- **C.** It is in BCNF
- **D.** It cannot violate any form because a key exists

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B — 2NF**

- **1NF:** All attributes are atomic, so 1NF is **satisfied**.
- **2NF:** Requires no **partial dependency** — no non-prime attribute may be functionally dependent on a *proper subset* of any candidate key.
  - Candidate key: `(sid, cid)`.
  - Non-prime attributes: `sname`, `grade`.
  - Given FD: `sid -> sname`, where `sid` $\subsetneq$ `(sid, cid)` and `sname` is non-prime.
  - This is a classic partial dependency, so **2NF is violated**.

Why the other options are incorrect:
- **A (1NF):** Explicitly satisfied because all attributes are atomic.
- **C (BCNF):** Cannot be in BCNF since it already fails 2NF (and `sid` is not a superkey).
- **D:** Every relation with distinct rows has a key, yet normalization violations routinely exist.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A partial dependency (`proper subset of CK → non-prime attribute`) immediately breaks 2NF.
- **Concept Card:** [Card 11 — Normal Forms Hierarchy (1NF → BCNF → 4NF)](../../../Flashcards/dbms-warehousing/card-11/README.md)
- **Navigation:** [← Previous](../q29/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q31/README.md)
