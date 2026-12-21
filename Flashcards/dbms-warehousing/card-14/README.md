# Card 14: Index Classification & B+ Tree Order Formulas

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M5 — File Organization, Block Math, Indexing, B+ Trees & Hashing |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q10](../checkpoints/README.md#checkpoint-q10), [Checkpoint Q11](../checkpoints/README.md#checkpoint-q11) |
| **Cross-Subject Bridges** | Upstream: [Card 13](../card-13/README.md) (Block Math) • Downstream: [Card 15](../card-15/README.md) (B+ Tree Splits & Height), [Python & DSA — Cards 11–15](../../python-dsa/README.md) (Trees & Search) |

## Front Prompt
Compare Dense/Sparse and Primary/Secondary indexes, and state the B+ tree internal & leaf capacity equations.

## Core Card Content
- **Dense index:** Entry for every search-key value (or every record). **Required** for secondary indexes on non-ordering fields.
- **Sparse index:** Typically 1 entry per data block (anchor key); requires data file to be **ordered** on the search key (primary/clustering index).
- **Internal B+ Node (order $p$):**
  $$p \cdot P_{\text{block}} + (p - 1) \cdot K \le B$$
- **Leaf B+ Node ($p_{\text{leaf}}$ entries):**
  $$p_{\text{leaf}} \cdot (K + P_{\text{rec}}) + P_{\text{next}} \le B$$
  *(Omit $P_{\text{next}}$ if already subtracted from $B$.)*

> **Exam Trap:** Internal nodes hold **block pointers** ($P_{\text{block}}$) and $p - 1$ separator keys; leaf nodes hold **record pointers** ($P_{\text{rec}}$) plus a sibling pointer for range scans.

## Deeper Explanation
- **Primary vs. Clustering vs. Secondary:**
  - *Primary index:* Ordered file sorted on a **key** field (sparse, 1 entry per data block).
  - *Clustering index:* Ordered file sorted on a **non-key** field (1 entry per *distinct* key value, pointing to first block containing it).
  - *Secondary index:* File is **not** ordered on this search key → **must be dense** (cannot skip records using anchor keys).
- **Why internal nodes don't hold $P_{\text{rec}}$ in a B+ tree:** Unlike classic B-trees, B+ trees store *all* record pointers (or actual records) exclusively in the leaf level. Keeping internal nodes free of record pointers dramatically increases fan-out $p$, making the tree shorter (fewer disk I/Os)!
- **Solving the internal node inequality cleanly:**
  $$p \cdot P_{\text{block}} + (p - 1) \cdot K \le B \iff p \cdot (P_{\text{block}} + K) \le B + K \implies p = \left\lfloor \frac{B + K}{P_{\text{block}} + K} \right\rfloor$$
  *(Always verify by plugging $p$ back into $p \cdot P_{\text{block}} + (p-1)\cdot K \le B$!)*
- **Minimum occupancy (half-full rule):** In a standard B+ tree of order $p$, every non-root internal node has at least $\lceil p/2 \rceil$ child pointers (and $\lceil p/2 \rceil - 1$ keys), and every non-root leaf node has at least $\lceil p_{\text{leaf}}/2 \rceil$ entries.

## Simple Worked Example
Given $B = 1024\text{ B}$, $K = 10\text{ B}$, $P_{\text{block}} = 6\text{ B}$, $P_{\text{rec}} = 8\text{ B}$, $P_{\text{next}} = 6\text{ B}$:
- **Internal node order $p$:**
  $$6p + 10(p - 1) \le 1024 \implies 16p \le 1034 \implies p \le 64.625 \implies \mathbf{p = 64}$$
  (64 block pointers, 63 keys; check: $64(6) + 63(10) = 384 + 630 = 1014 \le 1024$. ✓)
- **Leaf node capacity $p_{\text{leaf}}$:**
  $$p_{\text{leaf}}(10 + 8) + 6 \le 1024 \implies 18\,p_{\text{leaf}} \le 1018 \implies p_{\text{leaf}} \le 56.56 \implies \mathbf{p_{\text{leaf}} = 56}$$
  (Check: $56 \times 18 + 6 = 1008 + 6 = 1014 \le 1024$. ✓)

## Practice & Cross-Links
- **Checkpoints:** [Q10](../checkpoints/README.md#checkpoint-q10), [Q11](../checkpoints/README.md#checkpoint-q11)
- **Related PYQs:** [Q39](../../../Pyqs/dbms-warehousing/q39/README.md), [Q40](../../../Pyqs/dbms-warehousing/q40/README.md), [Q42](../../../Pyqs/dbms-warehousing/q42/README.md)
- **Navigation:** [← Previous](../card-13/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-15/README.md)
