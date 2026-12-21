# Q29: Predicate Logic (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization |
| **Question ID** | `Q29` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../../Flashcards/ai/card-14/README.md) |

## Question
The domain is $\{a, b\}$. $R$ holds exactly for $(a, a)$ and $(b, b)$. How many distinct domain elements $y$ satisfy $\forall x \, R(x, y)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0`

Test each candidate $y \in \{a, b\}$ against the condition "$R(x, y)$ holds for **all** $x \in \{a, b\}$":
- **$y = a$:** Requires $R(a, a)$ (true) **and** $R(b, a)$ (**false**). Fails.
- **$y = b$:** Requires $R(a, b)$ (**false**) **and** $R(b, b)$ (true). Fails.

Thus, **`0`** domain elements work as a single universal witness $y$.

*(Compare: $\forall x \, \exists y \, R(x, y)$ IS true in this domain because $x = a$ picks $y = a$ and $x = b$ picks $y = b$, whereas $\exists y \, \forall x \, R(x, y)$ is FALSE!)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** This is the minimal counterexample proving $\forall x \, \exists y \, R(x, y) \not\models \exists y \, \forall x \, R(x, y)$.
- **Concept Card:** [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../../Flashcards/ai/card-14/README.md)
- **Navigation:** [← Previous](../q28/README.md) • [All AI PYQs](../README.md) • [Next →](../q30/README.md)
