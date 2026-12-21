# Q01: State Spaces & BFS (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q01` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — State-Space Search & Four Evaluation Criteria](../../../Flashcards/ai/card-01/README.md) |

## Question
A robot can unlock a door only if it has collected a key. Which search state is sufficient to model this dependence, assuming no other changing conditions?

- **A.** Room alone
- **B.** Room and whether the key is held
- **C.** Only the number of moves already made
- **D.** Only the destination room

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** — Room and whether the key is held

A search state must satisfy the **Markov property** for planning: it must capture all information from the past that affects legal future actions, costs, and goal testing.

Here, both the robot's current location (to know which doors/transitions are adjacent) and a binary flag indicating whether it holds the key (to know whether a locked door can be traversed) determine all legal future actions.

Why the other options are incorrect:
- **A (Room alone):** Merges two distinct situations—being in the room *with* the key vs. *without* the key—which have different reachable futures.
- **C (Number of moves made):** Does not tell you where the robot is or whether it holds the key.
- **D (Only the destination room):** Static target information does not describe the robot's current situation.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always include every dynamic condition (like key possession) that affects future legal moves in the state representation—otherwise distinct situations collapse into one state.
- **Concept Card:** [Card 01 — State-Space Search & Four Evaluation Criteria](../../../Flashcards/ai/card-01/README.md)
- **Navigation:** [All AI PYQs](../README.md) • [Next →](../q02/README.md)
