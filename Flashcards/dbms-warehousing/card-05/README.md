# Card 05: Relational Division (÷)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M2 — Relational Algebra & Tuple Relational Calculus (TRC) |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q4](../checkpoints/README.md#checkpoint-q4) |
| **Cross-Subject Bridges** | Downstream: [Card 06](../card-06/README.md) (TRC universal quantifier), [Card 09](../card-09/README.md) (SQL double `NOT EXISTS`), [AI — Cards 14–16](../../ai/README.md) (FOL universal quantification) |

## Front Prompt
How do you express "for every / all" via Relational Division using basic RA operators?

## Core Card Content
Given `Takes(sid, cid)` and `Required(cid)`, find every `sid` paired with **all** `cid` in `Required`:

$$\text{Takes} \div \text{Required} = \pi_{\text{sid}}(\text{Takes}) - \pi_{\text{sid}}\!\Big(\big(\pi_{\text{sid}}(\text{Takes}) \times \text{Required}\big) - \text{Takes}\Big)$$

- **Step 1:** Form all candidate–required pairs (`Candidates × Required`).
- **Step 2:** Subtract actual enrolments (`− Takes`) to get `Missing` pairs.
- **Step 3:** Subtract disqualified IDs ($\pi_{\text{sid}}(\text{Missing})$) from `Candidates`.

> **Exam Trap:** Project extra columns out of `Takes` first so its schema is exactly `(sid, cid)`. If `Required` is empty, every candidate qualifies by vacuous truth (use $\pi_{\text{sid}}(\text{Student})$ as `Candidates` to include students with zero enrolments).

## Deeper Explanation
- **Why extra columns break division:** Suppose `Takes` has schema `(sid, cid, grade)`. Subtracting `Takes` from `Candidates × Required` is not even union-compatible unless you first project to `T = π_{sid, cid}(Takes)`. Also, even if `Required` had a `grade` column, you usually want to check courses regardless of grade.
- **Vacuous truth when `Required = ∅`:**
  - `Candidates × ∅ = ∅`
  - `∅ − Takes = ∅`
  - `π_sid(∅) = ∅`
  - `Candidates − ∅ = Candidates`
  That matches formal logic: $\forall r \in \emptyset,\, P(s, r)$ is **always `TRUE`** because no counterexample exists!
- **Choosing `Candidates` carefully:** Using $\pi_{\text{sid}}(\text{Takes})$ omits students who enrolled in zero courses. If the question asks for *"students who have taken all required courses"*, prefer $\pi_{\text{sid}}(\text{Student})$ whenever `Required` could be empty.

## Simple Worked Example
`Takes(sid, cid) = {(1, C1), (1, C2), (1, C3), (2, C1), (3, C2), (3, C3)}`
`Required(cid) = {(C1), (C2)}`

1. `Candidates` $= \pi_{\text{sid}}(\text{Takes}) = \{1, 2, 3\}$.
2. `Candidates × Required` $= \{(1,C1),(1,C2),(2,C1),(2,C2),(3,C1),(3,C2)\}$.
3. `Missing = (Candidates × Required) − Takes` $= \{(2, C2), (3, C1)\}$.
4. `Disqualified` $= \pi_{\text{sid}}(\text{Missing}) = \{2, 3\}$.
5. `Result = Candidates − Disqualified` $= \{1, 2, 3\} - \{2, 3\} = \mathbf{\{1\}}$.

*(Note: Student `1` also took extra course `C3`, which is allowed—division requires **at least** every row in `Required`, not exact set equality.)*

## Practice & Cross-Links
- **Checkpoints:** [Q4](../checkpoints/README.md#checkpoint-q4)
- **Related PYQs:** [Q11](../../../Pyqs/dbms-warehousing/q11/README.md), [Q14](../../../Pyqs/dbms-warehousing/q14/README.md)
- **Navigation:** [← Previous](../card-04/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-06/README.md)
