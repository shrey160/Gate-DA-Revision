# Q02: State Spaces & BFS (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q02` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — State-Space Search & Four Evaluation Criteria](../../../Flashcards/ai/card-01/README.md) |

## Question
A state representation allows 6 room locations and 2 independent binary key-possession flags. How many combinations does the representation contain, before checking reachability?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `24`

By the product rule of counting, the size of the Cartesian product state space is the product of the domain sizes of all independent state variables:

$$\text{State Space Size} = |\text{Rooms}| \times |\text{Key}_1| \times |\text{Key}_2| = 6 \times 2 \times 2 = 24$$

Note that this counts all syntactically possible combinations in the representation. Reachability constraints (e.g., a room being unreachable without holding a specific key) may shrink the actually reachable subset.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The *representational* state-space size is the product of variable cardinalities; distinguish it carefully from the smaller *reachable* state space.
- **Concept Card:** [Card 01 — State-Space Search & Four Evaluation Criteria](../../../Flashcards/ai/card-01/README.md)
- **Navigation:** [← Previous](../q01/README.md) • [All AI PYQs](../README.md) • [Next →](../q03/README.md)
