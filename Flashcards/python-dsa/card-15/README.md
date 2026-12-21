# Card 15: Open Addressing & Expected Probe Formulas

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M5 — Hash Functions, Load Factor, Chaining & Open Addressing |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q10](../checkpoints/README.md#checkpoint-q10) |
| **Cross-Subject Bridges** | Connects to [Card 14](../card-14/README.md) (Load factor $\alpha$) & [DBMS Hashing / Indexing](../../dbms-warehousing/card-14/README.md) |

## Front Prompt
Compare Linear, Quadratic, and Double Hashing, tombstone deletion, and expected probe bounds ($\alpha \le 1$).

## Core Card Content
- **Linear probing:** $(h'(k) + i) \bmod m \to$ causes **primary clustering** (only $m$ probe sequences).
- **Quadratic probing:** $(h'(k) + c_1 i + c_2 i^2) \bmod m \to$ **secondary clustering**; may **not** visit all slots.
- **Double hashing:** $(h_1(k) + i \cdot h_2(k)) \bmod m$ with $h_2(k) \ne 0$ coprime to $m \to \Theta(m^2)$ sequences, closest to uniform.
- **Deletion:** Mark slot as **deleted (tombstone)**, never empty, so searches don't stop early; inserts may reuse tombstones.
- **Uniform Open Addressing ($\alpha < 1$):**
  - Unsuccessful search / Insert: $\le \dfrac{1}{1 - \alpha}$
  - Successful search: $\le \dfrac{1}{\alpha} \ln\!\left(\dfrac{1}{1 - \alpha}\right)$

> **Exam Trap:** Inserting into an open-address table costs the **same** as an unsuccessful search: $\dfrac{1}{1 - \alpha}$.

## Deeper Explanation
- **Primary vs Secondary clustering:**
  - *Primary clustering (linear):* Any two keys that collide anywhere inside a contiguous run of occupied slots follow the exact same suffix and lengthen that run — long runs grow even faster.
  - *Secondary clustering (quadratic):* Two keys with the **same initial hash** $h'(k)$ share the identical probe sequence, even though different initial hashes diverge.
  - *Double hashing:* Two keys colliding at $h_1(k)$ almost certainly have different step sizes $h_2(k)$, eliminating both clustering types. Requiring $\gcd(h_2(k), m) = 1$ guarantees the probe sequence visits all $m$ slots before repeating (e.g., $m$ prime and $1 \le h_2(k) \le m - 1$).
- **Why tombstones are mandatory:** Suppose `10`, `17`, `24` all hash to slot `3` mod `7`, landing in slots `3, 4, 5`. Deleting `17` by marking slot `4` as `EMPTY` causes a later search for `24` to probe `3` (occupied by `10`), then `4` (`EMPTY`), and **falsely return "not found"**. Marking `4` as `DELETED` (tombstone) lets search continue to slot `5`.
- **When quadratic probing visits half the table:** For prime $m$ with $h(k, i) = (h'(k) + i^2) \bmod m$, the first $\lceil m/2 \rceil$ probes are guaranteed distinct — so insertion always succeeds if the table is at least half empty ($\alpha < 0.5$).

## Simple Worked Example
Insert `1, 4, 5, 6, 14, 15` into $m = 10$ with $h(x) = 3x \bmod 10$ and linear probing:
- `1`: $h(1) = 3 \to$ **slot 3**
- `4`: $h(4) = 12 \bmod 10 = 2 \to$ **slot 2**
- `5`: $h(5) = 15 \bmod 10 = 5 \to$ **slot 5**
- `6`: $h(6) = 18 \bmod 10 = 8 \to$ **slot 8**
- `14`: $h(14) = 42 \bmod 10 = 2$ (taken by `4`), `3` (taken by `1`), `4` (empty) $\to$ **slot 4**
- `15`: $h(15) = 45 \bmod 10 = 5$ (taken by `5`), `6` (empty) $\to$ **slot 6**

And if $\alpha = 0.8$ ($n = 80, m = 100$) under uniform open addressing:
- Expected unsuccessful / insert probes $= \frac{1}{1 - 0.8} = 5$.
- Expected successful probes $= \frac{1}{0.8} \ln 5 \approx 2.01$.

## Practice & Cross-Links
- **Checkpoints:** [Q10](../checkpoints/README.md#checkpoint-q10)
- **Related PYQs:** [Q36](../../../Pyqs/python-dsa/q36/README.md), [Q37](../../../Pyqs/python-dsa/q37/README.md), [Q38](../../../Pyqs/python-dsa/q38/README.md)
- **Navigation:** [← Previous](../card-14/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-16/README.md)
