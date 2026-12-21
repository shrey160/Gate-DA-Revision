# Card 03: Functions, Mutable Defaults, LEGB, Closures & Recursion

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 3 (Python) — Section 4 |
| **Module** | M1 — Python Core, Containers, Scope, Closures, Recursion & OOP |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 3 |
| **Related Checkpoint(s)** | [Checkpoint Q2](../checkpoints/README.md#checkpoint-q2), [Checkpoint Q3](../checkpoints/README.md#checkpoint-q3) |
| **Cross-Subject Bridges** | Connects to [Card 07](../card-07/README.md) (Recurrence solving) & [Card 08](../card-08/README.md) (Call stack = LIFO) |

## Front Prompt
How do default arguments, pass-by-object-reference, LEGB scope, closures, and recursion counts work?

## Core Card Content
- **Defaults:** Evaluated **once at `def` time**. A mutable default (`lst=[]`) is shared across all calls that omit it!
- **Pass-by-object-reference:** Mutating a parameter (`L.append(1)`) affects the caller; rebinding (`L = [0]`) is local only.
- **LEGB Scope:** Local $\to$ Enclosing $\to$ Global $\to$ Built-in. Assigning a name anywhere in a function makes it local for the **entire** function (reading before assigning $\to$ `UnboundLocalError`). Use `global` (module) or `nonlocal` (enclosing).
- **Closures:** Each outer call creates a fresh enclosing environment. Loop lambdas bind late — capture via default `lambda i=i: i`.
- **Recursion:** Total calls $C(n) = 1 + \sum C(\text{subcalls})$; max stack depth = longest nested chain (default limit ~1000).

> **Exam Trap:** `print(g(1), g(2), g(3))` evaluates **all** calls before printing — if `g` returns a shared default list, all three print the final mutated list!

## Deeper Explanation
- **Compile-time local binding (`UnboundLocalError`):** Python decides scope at compile time for each function body. Even if an assignment `x = 1` sits inside an unexecuted `if False:` branch, `x` is marked local everywhere in that function, so reading `x` before assigning raises `UnboundLocalError` instead of falling back to global `x`.
- **Why loop lambdas bind late:** A closure captures the *variable cell* (reference to `i`), not its numeric value at creation time. When the loop finishes with `i = 2`, every lambda reads `i == 2`. Fix: bind the current value as a default parameter `lambda x, i=i: x + i` (evaluated at creation time).
- **Safe mutable default idiom:**
  ```python
  def add(x, items=None):
      if items is None:
          items = []
      items.append(x)
      return items
  ```
- **Call count vs return value vs stack depth:** Distinguish these three in GATE NAT questions! For `depth(n)` returning `0` at `n == 0` else `1 + depth(n // 2)`, `depth(8)` returns `4` (4 non-base additions), makes **5** total calls (`8, 4, 2, 1, 0`), and reaches stack depth **5**.

## Simple Worked Example
Trace the shared mutable default trap:
```python
def g(x, acc=[]):
    acc.append(x)
    return acc

print(g(1), g(2), g(3))
```
1. `g(1)` appends `1` $\to$ `acc` is `[1]`, returns reference to `acc`.
2. `g(2)` appends `2` $\to$ `acc` is `[1, 2]`, returns reference to the **same** `acc`.
3. `g(3)` appends `3` $\to$ `acc` is `[1, 2, 3]`, returns reference to the **same** `acc`.
4. `print` receives `(acc, acc, acc)` and prints `[1, 2, 3] [1, 2, 3] [1, 2, 3]`.

## Practice & Cross-Links
- **Checkpoints:** [Q2](../checkpoints/README.md#checkpoint-q2), [Q3](../checkpoints/README.md#checkpoint-q3)
- **Related PYQs:** [Q09](../../../Pyqs/python-dsa/q09/README.md), [Q10](../../../Pyqs/python-dsa/q10/README.md), [Q11](../../../Pyqs/python-dsa/q11/README.md), [Q12](../../../Pyqs/python-dsa/q12/README.md)
- **Navigation:** [← Previous](../card-02/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-04/README.md)
