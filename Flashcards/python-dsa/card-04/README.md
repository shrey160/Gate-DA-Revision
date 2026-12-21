# Card 04: Comprehensions, Generators & OOP / MRO

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 3 (Python) — Section 4 |
| **Module** | M1 — Python Core, Containers, Scope, Closures, Recursion & OOP |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 3 |
| **Related Checkpoint(s)** | [Checkpoint Q2](../checkpoints/README.md#checkpoint-q2) |
| **Cross-Subject Bridges** | Connects to [Card 02](../card-02/README.md) (Hashability & containers) & [Card 10](../card-10/README.md) (`class Node` linked-list OOP) |

## Front Prompt
How do comprehensions, single-pass generators, class vs instance attributes, and C3 MRO behave?

## Core Card Content
- **Comprehensions:** Filter `if` goes **after** `for`; conditional value `a if c else b` goes **before** `for`. Nested `for` reads **left to right**.
- **Generators:** `yield` or `(x for x in it)` runs lazily in $O(1)$ extra space; iterators/generators are **single-pass** (exhausted after `sum(g)`, `list(g)`, or `in`).
- **OOP Lookup:** Instance $\to$ Class $\to$ Base classes. Assigning `self.x = v` creates an instance attribute (shadowing class `x`), whereas mutating a class list via `self.items.append(v)` mutates the **shared class list**.
- **MRO & Dunders:** Multiple inheritance uses **C3 linearisation** (child before parents, left-to-right). Diamond `D(B, C)` with `B(A)`, `C(A)` has MRO `D → B → C → A → object`; `super()` steps along MRO.

> **Exam Trap:** Defining `__eq__` without `__hash__` sets `__hash__ = None` (unhashable). `__x` inside `class M` is name-mangled to `_M__x`.

## Deeper Explanation
- **Nested comprehension order matches nested loops:**
  `[(r, c) for r in range(2) for c in range(3) if r != c]` is equivalent to:
  ```python
  for r in range(2):
      for c in range(3):
          if r != c:
              res.append((r, c))
  ```
- **Generator exhaustion trap:**
  `g = (x for x in range(3)); s1 = sum(g); s2 = sum(g)` yields `s1 = 3` and `s2 = 0` because `g` is already exhausted after the first pass.
- **C3 MRO in diamond inheritance:** Notice `B` does **not** jump straight to `A` before visiting `C`! Because `C` is a subclass of `A`, C3 ensures every subclass appears before all its bases while preserving left-to-right declaration order `B` before `C`. Thus `D.__mro__` is `(D, B, C, A, object)`.
- **Why `__eq__` kills `__hash__`:** Python enforces the hash invariant `a == b ==> hash(a) == hash(b)`. Overriding equality could break the default identity-based hash, so Python disables hashing (`__hash__ = None`) unless you explicitly define `__hash__`.

## Simple Worked Example
Trace class attribute shadowing vs shared mutation:
```python
class Bag:
    count = 0
    items = []

a, b = Bag(), Bag()
a.count += 1          # reads Bag.count (0), assigns instance attr a.count = 1
a.items.append('x')   # mutates shared Bag.items in place!
```
1. `a.count += 1` evaluates `a.count` via class lookup (`0`), computes `1`, and binds `a.count = 1` on instance `a` only.
2. `b.count` is still `0`, `Bag.count` is still `0`, and `a.count` is `1`.
3. `a.items.append('x')` performs no rebinding — it mutates `Bag.items` directly, so `a.items == b.items == Bag.items == ['x']`.

## Practice & Cross-Links
- **Checkpoints:** [Q2](../checkpoints/README.md#checkpoint-q2)
- **Related PYQs:** [Q03](../../../Pyqs/python-dsa/q03/README.md), [Q06](../../../Pyqs/python-dsa/q06/README.md), [Q08](../../../Pyqs/python-dsa/q08/README.md), [Q30](../../../Pyqs/python-dsa/q30/README.md)
- **Navigation:** [← Previous](../card-03/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-05/README.md)
