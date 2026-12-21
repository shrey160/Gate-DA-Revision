# Card 02: Slicing & Built-in Containers (List, Tuple, Dict, Set)

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 3 (Python) — Section 4 |
| **Module** | M1 — Python Core, Containers, Scope, Closures, Recursion & OOP |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | [Checkpoint Q1](../checkpoints/README.md#checkpoint-q1) |
| **Cross-Subject Bridges** | Connects to [Card 14](../card-14/README.md) (Hash tables backing `dict`/`set`) & [Card 22](../card-22/README.md) (Timsort in `sort()`/`sorted()`) |

## Front Prompt
What are the key mutability, copying, slicing, and method differences across Python's containers?

## Core Card Content
- **Slicing `s[start:stop:step]`:** `stop` is exclusive; out-of-range slices clip silently (unlike indexing $\to$ `IndexError`). `s[::-1]` reverses; mismatched direction gives empty.
- **Lists:** Dynamic array; $O(1)$ index & amortized `append(x)` (adds 1 item, returns `None`); `extend(it)` / `+=` mutates in place; `L = L + [x]` creates a new list. `sort()` is in-place (returns `None`); `sorted()` returns a new list (Timsort, stable).
- **Copying:** `b = a` aliases; `a[:]` / `a.copy()` is shallow (shares inner mutables); `copy.deepcopy(a)` copies recursively.
- **Tuples, Dicts, Sets:** 1-tuple needs comma `(1,)`. Hashable = immutable all the way down. Dicts preserve insertion order (3.7+); `d.get(k, 0)` avoids `KeyError`. Empty set is `set()` (`{}` is empty dict).

> **Exam Trap:** `[[0]*2]*2` shares the same inner list. On `t = (1, [2])`, `t[1] += [3]` raises `TypeError` yet mutates `t` to `(1, [2, 3])`!

## Deeper Explanation
- **Why `t[1] += [3]` both mutates and crashes:** In Python bytecode, `t[1] += [3]` executes three steps: (1) load `t[1]` (`[2]`), (2) call list's in-place `__iadd__([3])`, which mutates the list to `[2, 3]` and returns the same list object, and (3) execute `STORE_SUBSCR` to assign that object back to `t[1]`. Because `tuple` does not support item assignment, step 3 raises `TypeError` — after the inner list was already mutated!
- **Shallow vs Deep copy invariant:** `b = a[:]` allocates a *new* outer list whose elements are references to the *same* inner objects as `a`. Replacing `b[0] = ...` does not touch `a`, whereas mutating `b[0].append(...)` modifies `a[0]` too.
- **Hashability check:** A container is hashable only if it is immutable **recursively** — `(1, 2)` is hashable, `(1, [2])` is **not** hashable.
- **Mismatched slice direction:** `'PYTHON'[4:1:1]` returns `''` (positive step cannot move from index 4 down to 1). Negative step `'PYTHON'[4:1:-1]` returns `'OHT'`.

## Simple Worked Example
Trace shallow copy aliasing:
```python
a = [[1], [2]]
b = a[:]
b[0].extend([3, 4])
b.append([5])
```
1. `a` holds `[ref0, ref1]` where `ref0 -> [1]`, `ref1 -> [2]`.
2. `b = a[:]` creates a new outer list `[ref0, ref1]` sharing `ref0` and `ref1`.
3. `b[0].extend([3, 4])` mutates `ref0` in place to `[1, 3, 4]`. Now `a[0]` is also `[1, 3, 4]` (`len(a[0]) == 3`).
4. `b.append([5])` adds a third slot only to `b`'s outer list; `a` still has length `2`.

To build independent rows of a $3 \times 2$ grid, use `[[0]*2 for _ in range(3)]` instead of `[[0]*2]*3`.

## Practice & Cross-Links
- **Checkpoints:** [Q1](../checkpoints/README.md#checkpoint-q1)
- **Related PYQs:** [Q04](../../../Pyqs/python-dsa/q04/README.md), [Q05](../../../Pyqs/python-dsa/q05/README.md), [Q06](../../../Pyqs/python-dsa/q06/README.md), [Q07](../../../Pyqs/python-dsa/q07/README.md), [Q08](../../../Pyqs/python-dsa/q08/README.md)
- **Navigation:** [← Previous](../card-01/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-03/README.md)
