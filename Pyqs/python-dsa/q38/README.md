# Q38: Hashing (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M6 — Trees, Binary Search Trees (BSTs) & Hashing |
| **Question ID** | `Q38` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 15 — Open Addressing & Expected Probe Formulas](../../../Flashcards/python-dsa/card-15/README.md) |

## Question

Why is a deleted slot often marked with a tombstone in a linearly probed open-addressing table?

- **A.** To ensure every key receives a different initial hash.
- **B.** To keep later colliding keys reachable along their probe sequence.
- **C.** To turn all unsuccessful searches into $O(1)$ worst-case searches.
- **D.** To force the table to contain no empty slots.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B**

In open addressing, search terminates as soon as it encounters a truly **empty** slot. If deleting a key reverted its slot to empty, any later key that had collided at that slot and probed further down the chain would become unreachable—causing search to falsely report it as absent.

Marking the deleted slot with a **tombstone** (deleted sentinel) solves this:
- **Search** treats tombstones as occupied and continues probing.
- **Insert** can reuse a tombstone slot for a new key.

**Why other options are false:**
- **A:** Tombstones do not change the hash function $h(k)$.
- **C:** Tombstones actually *slow down* unsuccessful searches because searches must probe past them.
- **D:** The table still contains empty slots that terminate unsuccessful probes.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Never clear a deleted slot to `EMPTY` in open addressing—use a `TOMBSTONE` so search keeps probing past it while insert can reuse it.
- **Concept Card:** [Card 15](../../../Flashcards/python-dsa/card-15/README.md)
- **Navigation:** [← Previous](../q37/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q39/README.md)
