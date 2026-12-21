# Card 15: B+ Tree Splits, Height & Dynamic Hashing

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M5 — File Organization, Block Math, Indexing, B+ Trees & Hashing |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | [Checkpoint Q10](../checkpoints/README.md#checkpoint-q10), [Checkpoint Q11](../checkpoints/README.md#checkpoint-q11) |
| **Cross-Subject Bridges** | Upstream: [Card 14](../card-14/README.md) (B+ Tree Order) • Downstream: [Python & DSA — Cards 11–15](../../python-dsa/README.md) (Hashing & Balanced Trees) |

## Front Prompt
How do B+ tree leaf vs internal splits differ, how many disk I/Os does a lookup take, and how do hashing schemes compare?

## Core Card Content
- **Leaf split:** Split entries across two leaves and **copy** the right leaf's first key up to the parent (every data key stays in the leaves).
- **Internal split:** **Push (move, do not copy)** the middle separator key up to the parent.
- **Lookup I/O cost:** An uncached B+ tree of height $h$ reads $h$ index blocks (root → leaf) $+ 1$ data block (if leaf stores RID rather than full record).
- **Hashing:**
  - *Static hashing:* builds overflow chains when buckets fill.
  - *Extendible hashing:* uses a $2^d$ directory with global depth $d$ and local depth $d_i$ (doubles directory when $d_i = d$ overflows).
  - *Linear hashing:* splits buckets sequentially in rounds without a directory.

> **Exam Trap:** Always check whether a GATE question counts the data-block fetch in total I/Os and whether the root is cached.

## Deeper Explanation
- **Why leaf splits *copy* while internal splits *push*:**
  - Leaves contain the actual data entries (or RIDs). Deleting a key from the leaf layer would break equality and range scans—so a leaf split **copies** the smallest key of the right leaf up to act as a router.
  - Internal nodes only store *routing separators*. Pushing the middle key upward avoids wasting a redundant separator slot inside either child internal node.
- **Range queries: B+ Tree vs. Hash Index:**
  - B+ tree leaves are linked sequentially in sorted key order → a range query `[lo, hi]` costs $h$ I/Os to reach `lo`, then sequential leaf hops.
  - Hashing scatters keys uniformly via $h(k)$ → great for point equality ($O(1)$ expected), terrible for ranges (must scan all buckets).
- **Extendible hashing split rule:**
  - When bucket $i$ overflows:
    - If $d_i < d$: **Do not double the directory**; just split bucket $i$ into two buckets with local depth $d_i + 1$ and repoint half of its directory slots.
    - If $d_i = d$: **Double the directory** ($d \leftarrow d + 1$, size $2^d$), then split bucket $i$ ($d_i \leftarrow d_i + 1$).

## Simple Worked Example
Suppose a B+ tree has max leaf capacity $3$ entries and contains `[10, 20, 30]`. Insert `25`:
- Overflows to `[10, 20, 25, 30]` → split into left `[10, 20]` and right `[25, 30]`.
- **Copy** right leaf's first key `25` up to a new root `[25]`.
- Result: Root `[25]` → Left leaf `[10, 20]`, Right leaf `[25, 30]` (`25` still lives in the right leaf!).
- **Lookup I/Os for key `25`** (uncached, 2 index levels: root + leaf, RID pointer):
  `1 (root)` + `1 (leaf)` + `1 (data block)` = **`3` page reads**.

## Practice & Cross-Links
- **Checkpoints:** [Q10](../checkpoints/README.md#checkpoint-q10), [Q11](../checkpoints/README.md#checkpoint-q11)
- **Related PYQs:** [Q38](../../../Pyqs/dbms-warehousing/q38/README.md), [Q41](../../../Pyqs/dbms-warehousing/q41/README.md), [Q42](../../../Pyqs/dbms-warehousing/q42/README.md)
- **Navigation:** [← Previous](../card-14/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-16/README.md)
