Lecture 15

## Indexes
An **index** is an ***auxiliary*** (supports the database) ***persistent*** (updates do not erase previous states) data structure.

For example, in a query `SELECT * FROM Users WHERE name = 'Alpha';`, without an index on `name`, we must scan the entire table to find the match. If we have an index on `name`, we can simply *go directly* to the results.

An index on an `attribute` can speed up:
- `attribute = value`
- `attribute > value` (on ordered, non-hash index)

An index on `(attr1, attr2, ..., attrn)` can speed up:
- `attr1 = value1 AND attr2 = value2 AND ...`
- `(attr1, attr2, ...) > (value1, value2, ...)` (on ordered, non-hash index)

If we make an index *Users*(name, age), this will speed up searches `name = value`, **but not** `age = value` unless it also matches the name first `name = value AND age = value`.

In [[1_SQL Basics#SQL|SQL]], indexes can be created using:
```sql
CREATE INDEX indexname ON tablename(col1, col2)
```

If we add `UNIQUE` before `INDEX`, it will also enforce that the specified columns are [[2_Relational Data Model#Keys|keys]] of the table.

Indexes are usually **automatically created** for `PRIMARY KEY` and any `UNIQUE` declarations. Many indexes can be made for one table.

> [!warning] Creating indexes doesn't always improve performance.
> Indexes take space on the [[1_Physical Data Organization#Storage Hierarchy|disk]] and need to be maintained on every update.

### Clustered vs Unclustered
An index can be **clustered** or **unclustered**. 

![[Screenshot 2026-11-25 at 8.38.16 AM.png|500]]

A clustered index stores keys **in their order**, which requires these keys to be sorted.
An unclustered index stores key-value pairs with values being **pointers** to the actual rows.

### Dense vs Sparse
An index can be **dense** or **sparse**.

A **clustered** index ***can*** be sparse, by only having one index for each "block", making the index size small and may fit in memory. 

A dense index has one key-value **per each** search key, and can directly tell if a record exists.

### Primary vs Secondary
A **primary index** is automatically created for **the primary key** of a table. These records are usually clustered, and therefore can be sparse.

Any `UNIQUE` attributes or manually created indexes are **secondary indexes**, which are usually dense.

### B+ Tree
If an index is **clustered** but too big, we can put **another sparse index** on top of it.

![[Screenshot 2026-11-25 at 8.50.17 AM.png|500]]

A B+ tree creates a **node hierarchy**. A parent node contains pointers to its children. A balanced B+ tree guarantees good performance.

For example, in this tree, the left arrow of the root node points to every elements $<100$, and the right arrow points to every elements $\geq 100$.

The `[ 120 150 180 ]` has 4 arrows, each one pointing to elements:
- $x<120$
- $120 \leq x <150$
- $150 \leq x < 180$
- $x \geq 180$

The leaf nodes point to the **actual row** for each value.

The number of I/O needed to reach the actual row is the **height of the tree**, which is $\log_{\text{fanout}}N$. The fanout is usually large (in hundreds).

Since B+ tree can handle **range queries**, most commercial DBMS opt to use it instead of hashing-based indexes.