# Card 13: File Organization & Block Calculations

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M5 — File Organization, Block Math, Indexing, B+ Trees & Hashing |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q9](../checkpoints/README.md#checkpoint-q9) |
| **Cross-Subject Bridges** | Downstream: [Card 14](../card-14/README.md) (B+ Tree order & sparse index blocks), [Python & DSA — Hashing & Trees](../../python-dsa/README.md) |

## Front Prompt
What are the unspanned vs spanned block formulas and I/O costs for Heap, Ordered, and Hash files?

## Core Card Content
- **Unspanned:** $\text{bfr} = \lfloor B / r \rfloor$, $\quad \text{blocks} = \lceil N / \text{bfr} \rceil$
- **Idealized Spanned:** $\text{blocks} = \lceil (N \cdot r) / B \rceil$
- **Variables:** $B =$ usable block payload (subtract page header/slot bytes first!), $r =$ record size, $N =$ total records.
- **Heap (unordered):** Fast insert ($O(1)$); equality search avg $b/2$, unsuccessful scan $= b$ blocks.
- **Ordered (sequential):** Binary search takes $\lceil \log_2 b \rceil$ block probes for equality/range start; inserts need shifts or overflow blocks.
- **Hash file:** Expected $O(1)$ equality lookup; poor for range queries; collisions/overflow prevent a strict 1-I/O guarantee.
- **Slotted pages:** Slot directory maps slot IDs to variable-length record offsets, keeping RIDs stable when records move within a page.

> **Exam Trap:** Never plug raw disk block size into $B$ if page headers or per-record slot overheads are specified.

## Deeper Explanation
- **Floor then ceiling in unspanned:** A record *cannot* be split across two blocks in unspanned storage, so you first take $\lfloor B/r \rfloor$ to get whole records per block (discarding unused tail bytes inside each block), then take $\lceil N / \text{bfr} \rceil$ to accommodate the remaining records on a final partial block.
- **Per-record overhead (e.g., slot entry or record header):** If each record needs $s$ bytes of slot pointer inside the page, then each record effectively consumes $r + s$ bytes of usable space: $\text{bfr} = \lfloor B / (r + s) \rfloor$.
- **Why slotted pages preserve Record IDs (RIDs):** An RID is `(page_id, slot_no)`. When a page is compacted or a variable-length record grows/shifts inside the page, only the offset stored inside slot `slot_no` updates—external indexes holding `(page_id, slot_no)` never break!
- **Heap successful vs. unsuccessful scan:**
  - *Successful* search on a unique key stops upon finding the match → average $b/2$ (or $(b+1)/2$) block reads.
  - *Unsuccessful* search (or non-unique key search) must scan all **$b$** blocks.

## Simple Worked Example
Block size $= 4096\text{ B}$, page header $= 96\text{ B}$, record size $r = 120\text{ B}$, $N = 1000$ records, slot pointer per record $= 8\text{ B}$:
- Usable payload: $B = 4096 - 96 = 4000\text{ B}$.
- Effective space per record: $120 + 8 = 128\text{ B}$.
- Unspanned $\text{bfr} = \lfloor 4000 / 128 \rfloor = \lfloor 31.25 \rfloor = \mathbf{31}$ records/block.
- Total blocks $= \lceil 1000 / 31 \rceil = \lceil 32.26 \rceil = \mathbf{33}$ blocks (last block holds $1000 - 32 \times 31 = 8$ records).

## Practice & Cross-Links
- **Checkpoints:** [Q9](../checkpoints/README.md#checkpoint-q9)
- **Related PYQs:** [Q35](../../../Pyqs/dbms-warehousing/q35/README.md), [Q36](../../../Pyqs/dbms-warehousing/q36/README.md), [Q37](../../../Pyqs/dbms-warehousing/q37/README.md), [Q38](../../../Pyqs/dbms-warehousing/q38/README.md)
- **Navigation:** [← Previous](../card-12/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-14/README.md)
