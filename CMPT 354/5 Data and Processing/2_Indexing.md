Lecture 15

## Indexes
An **index** is an ***auxiliary*** (supports the database) ***persistent*** (updates do not erase previous states) data structure.

For example, in a query `SELECT * FROM Users WHERE name = 'Alpha';`, without an index on `name`, we must scan the entire table to find the match. If we have an index on `name`, we can simply *go directly* to the results.

An index on an `attribute` can speed up:
- `attribute = value`
- `attribute > value` (sometimes depending on the index type)

An index on `(attr1, attr2, ..., attrn)` can speed up:
- `attr1 = value1 AND attr2 = value2 AND ...`
- `(attr1, attr2, ...) > (value1, value2, ...)` (sometimes depending on the index type)

If we make an index *Users*(name, age), this will speed up searches `name = value`, **but not** `age = value` unless it also matches the name first `name = value AND age = value`.

In [[1_SQL Basics#SQL|SQL]], indexes can be created using:
```sql
CREATE INDEX indexname ON tablename(col1, col2)
```

If we add `UNIQUE` before `INDEX`, it will also enforce that the specified columns are [[2_Relational Data Model#Keys|keys]] of the table.

Indexes are usually **automatically created** for `PRIMARY KEY` and any `UNIQUE` declarations. Many indexes can be made for one table.

> [!warning] Creating indexes doesn't always improve performance.
> Indexes take space on the [[1_Physical Data Organization#Storage Hierarchy|disk]] and need to be maintained on every update.



