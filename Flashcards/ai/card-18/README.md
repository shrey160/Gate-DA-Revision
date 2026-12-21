# Card 18: Conditional Independence & d-Separation (The 3 Triples)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M6 — Reasoning Under Uncertainty |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 12 |
| **Related Checkpoint(s)** | [Checkpoint Q15](../checkpoints/README.md#checkpoint-q15) |
| **Cross-Subject Bridges** | Upstream: [Maths Card 03 (`maths`)](../../maths/card-03/README.md) (Conditional Independence) |

## Front Prompt
State the **3 canonical BN triples** and the exact **d-Separation rules** for determining whether $X \perp Y \mid Z$.

## Core Card Content
**Why it works:** Think of probabilistic influence flowing like water along any **undirected path** between $X$ and $Y$. A path is **blocked** if **at least one triple** on it is inactive. **$X \perp Y \mid Z$** holds iff **EVERY** undirected path between $X$ and $Y$ is blocked given observed set $Z$!

| Structure | Pattern | Unobserved $B$ ($B \notin Z$) | Observed $B$ ($B \in Z$) | Intuition |
| :--- | :--- | :--- | :--- | :--- |
| **Causal Chain** | $A \to B \to C$ | **Active (Open)** | **Blocked** | Knowing $B$ blocks info flow $A \leftrightarrow C$ |
| **Common Cause (Fork)** | $A \leftarrow B \to C$ | **Active (Open)** | **Blocked** | Knowing common cause $B$ decouples $A$ & $C$ |
| **Common Effect (Collider / V)** | $A \to B \leftarrow C$ | **Blocked** *(if $B$ & all desc. $\notin Z$)* | **Active (Open!)** *(if $B$ or any desc. $\in Z$)* | **Explaining Away!** Observing effect couples independent causes |

> **Exam Trap (Biggest GATE AI Trap!):** Colliders work in the **exact opposite way** from Chains and Forks! Observing a collider — or even **any descendant of a collider** — **UNBLOCKS** the path and makes two independent causes **dependent**!

## Deeper Explanation
1. **Undirected paths matter!** When checking d-separation between $X$ and $Y$, ignore arrow directions when enumerating simple paths—only use arrow directions *at each triple along the path* to classify that triple as a chain, fork, or collider!
2. **One blocked triple kills the whole path; one active path breaks d-separation!**
   - To prove **$X \perp Y \mid Z$**, **every** path must have **at least one** blocked triple.
   - To prove **$X \not\perp Y \mid Z$** (possible dependence), finding **even one** fully active path suffices!
3. **Classic "Explaining Away" intuition:** Suppose `Burglary → Alarm ← Earthquake` (`Burglary` and `Earthquake` are independent causes).
   - Before you hear the alarm, knowing an earthquake occurred tells you nothing about a burglary (`B ⊥ E`).
   - Once you hear the alarm (`Alarm ∈ Z`), learning that an earthquake happened **explains away** the alarm and dramatically *lowers* the probability of a burglary (`B ⊥̸ E | Alarm`)!
4. **Parameter-specific independence caveat:** d-separation guarantees **structural independence** (holds for *every* CPT assignment). Conversely, an **active** path means dependence is *possible*—specific numerical CPT choices could accidentally cancel out and create independence anyway (lack of faithfulness; see [Q40](../../../Pyqs/ai/q40/README.md)).

## Simple Worked Example
Consider the DAG: $A \to C \leftarrow B$, $C \to D$, $E \to A$.

- **Test 1: $A \perp B \mid \emptyset$?**
  - Only path: $A \to C \leftarrow B$ (collider at $C$).
  - Neither $C$ nor its descendant $D$ is observed → **Blocked** → **Yes, $A \perp B$.**
- **Test 2: $A \perp B \mid D$?**
  - Only path: $A \to C \leftarrow B$.
  - Descendant $D$ of collider $C$ IS observed → **Active!** → **No, $A \not\perp B \mid D$.**
- **Test 3: $E \perp C \mid A$?**
  - Only path: $E \to A \to C$ (chain at $A$).
  - Middle node $A$ is observed → **Blocked** → **Yes, $E \perp C \mid A$.**
- **Test 4: $E \perp B \mid D$?**
  - Only path: $E \to A \to C \leftarrow B$.
  - Triple $(E \to A \to C)$ is a chain with $A \notin Z$ (**Active**).
  - Triple $(A \to C \leftarrow B)$ is a collider with descendant $D \in Z$ (**Active**).
  - **Every** triple is active → path is active → **No, $E \not\perp B \mid D$.**

## Practice & Cross-Links
- **Checkpoints:** [Q15](../checkpoints/README.md#checkpoint-q15)
- **Related PYQs:** [Q37](../../../Pyqs/ai/q37/README.md), [Q38](../../../Pyqs/ai/q38/README.md), [Q39](../../../Pyqs/ai/q39/README.md), [Q40](../../../Pyqs/ai/q40/README.md)
- **Navigation:** [← Previous](../card-17/README.md) • [All AI Cards](../README.md) • [Next →](../card-19/README.md)
