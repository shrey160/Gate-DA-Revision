# Q48: Variable Elimination (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q48` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md) |

## Question
Which statements about sum–product variable elimination are correct?

- **A.** Different valid elimination orders give the same exact posterior.
- **B.** Every query variable must be summed out before reporting its distribution.
- **C.** To eliminate $X$, join all current factors involving $X$ and then sum $X$ out.
- **D.** A zero final normalizer prevents defining the usual conditional posterior.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluate each statement:
- **A (Correct):** By associativity, commutativity, and distributivity of sum–product algebra, any valid elimination ordering produces the exact same posterior (only the intermediate factor sizes and runtime change).
- **B (Incorrect):** Query variables must be **kept** in the final factor so you can read off and normalize their distribution—only hidden (non-query, non-evidence) variables are summed out.
- **C (Correct):** That is the exact definition of one elimination step: multiply (pointwise join) all factors whose scope contains $X$, then marginalize $X$ out of that product.
- **D (Correct):** The final normalizer equals $P(e)$. If $P(e) = 0$ (impossible evidence), the conditional posterior $P(q \mid e) = P(q, e) / P(e)$ involves division by zero and is undefined.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Elimination order affects **computational complexity** (treewidth), never the **exact answer**—and never sum out a query variable!
- **Concept Card:** [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md)
- **Navigation:** [← Previous](../q47/README.md) • [All AI PYQs](../README.md) • [Next →](../q49/README.md)
