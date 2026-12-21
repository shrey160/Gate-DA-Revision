# Card 14: Hash Functions, Load Factor & Separate Chaining

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M5 — Hash Functions, Load Factor, Chaining & Open Addressing |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q10](../checkpoints/README.md#checkpoint-q10) |
| **Cross-Subject Bridges** | Connects to [Card 02](../card-02/README.md) (Python `dict`/`set` hashability) & [Maths Card 03](../../maths/card-03/README.md) (Probability & expectation) |

## Front Prompt
Define load factor $\alpha$, division/multiplication hashing, and separate chaining complexities & probabilities.

## Core Card Content
- **Load factor:** $\alpha = n / m$ (where $n$ = stored keys, $m$ = table slots/buckets).
- **Division method:** $h(k) = k \bmod m$ (choose **prime $m$** not close to a power of 2 or 10).
- **Multiplication method:** $h(k) = \lfloor m (k A \bmod 1) \rfloor$ ($A \approx \frac{\sqrt{5}-1}{2} \approx 0.618$).
- **Separate Chaining:** Linked list per slot; $\alpha$ **may exceed 1**. Insert at head: $O(1)$. Under simple uniform hashing:
  - Unsuccessful search $= \Theta(1 + \alpha)$
  - Successful search $= \Theta(1 + \alpha/2)$
  - Worst case $= O(n)$
- **Probability facts (uniform hashing):**
  - $P(\text{slot empty after } n \text{ inserts}) = \left(1 - \frac{1}{m}\right)^n$
  - Expected empty slots $= m\left(1 - \frac{1}{m}\right)^n$
  - Expected colliding pairs $= \frac{\binom{n}{2}}{m} = \frac{n(n-1)}{2m}$

> **Exam Trap:** Birthday paradox makes collisions likely around $\sqrt{m}$ keys (well before $n > m$).

## Deeper Explanation
- **Indicator random variable proof for expected colliding pairs:** There are $\binom{n}{2}$ unordered pairs of distinct keys. Under simple uniform hashing, each pair lands in the same slot with probability $1/m$. By linearity of expectation (no independence needed!):
  $$\mathbb{E}[\text{collisions}] = \binom{n}{2} \cdot \frac{1}{m}$$
- **Why $\alpha$ can exceed 1 in chaining:** Each bucket stores a dynamically growing linked list (no fixed slot ceiling). When $n = 12$ keys sit in $m = 5$ buckets, $\alpha = 2.4$ is perfectly valid.
- **Why `1 + α/2` for successful search vs `1 + α` for unsuccessful:** An unsuccessful search traverses an entire chain of average length $\alpha$. A successful search finds the target roughly halfway down its chain (more precisely $1 + \frac{\alpha}{2} - \frac{\alpha}{2n}$).

## Simple Worked Example
Suppose $n = 10$ keys are hashed uniformly into $m = 20$ buckets with separate chaining:
1. Load factor: $\alpha = n/m = 10/20 = 0.5$.
2. Expected probes for unsuccessful search: $1 + \alpha = 1.5$.
3. Expected colliding pairs: $\binom{10}{2} / 20 = 45 / 20 = 2.25$ pairs.
4. Expected empty buckets: $20(1 - 1/20)^{10} = 20(0.95)^{10} \approx 20 \times 0.5987 \approx 11.97$.

## Practice & Cross-Links
- **Checkpoints:** [Q10](../checkpoints/README.md#checkpoint-q10)
- **Related PYQs:** [Q08](../../../Pyqs/python-dsa/q08/README.md), [Q36](../../../Pyqs/python-dsa/q36/README.md), [Q37](../../../Pyqs/python-dsa/q37/README.md)
- **Navigation:** [← Previous](../card-13/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-15/README.md)
