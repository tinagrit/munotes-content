Lecture 16

## Query Processing Algorithms
There are many ways to process the same query. The best choice depends on the situation, so we let the **query optimizer** choose at runtime.

### Scanning-based
**Table scans** handle selection and projection. It scans the whole table $R$, then process the query.
- \# of I/O required: number of memory blocks of the table $B(R)$
- If we are searching by key, we can stop the scan early
- Memory required: 1 for loading data, and 1 for outputting

**Nested loop joins** handle the $\bowtie_{p}$ [[3_Relational Algebra#Join|operator]]. $R\bowtie_{p}S$ calls $R$ in the outer loop, and $S$ in the inner loop.
- \# of I/O required: $B(R)+|R|\cdot B(S)$, since blocks of $R$ are loaded into memory once, but blocks of $S$ are loaded $|R|$ times in the inner loop.
- Memory required: 3

```
for each block BR in R:
	for each r in BR:
		for each block BS in S:
			for each s in BS:
				return rs if p == true for r,s
```

We can improve this algorithm by using **block-based nested loop joins**. It iterates differently:

```
for each block BR in R:
	for each block BS in S:
		for each r in BR:
			for each s in BS:
				return rs if p == true for r,s
```

This only requires blocks of $S$ to be loaded $B(R)$ times, resulting in \# of I/O required: $B(R)+B(R)\cdot B(S)$.

To improve further, stuff the memory with as much of $R$ as possible, and join $S$ as it is streamed by. This reduces the I/O needed to roughly $B(R)\cdot B(S)/M$ for $M$ memory required.

If many tuples join or join behaviour is unpredictable, nested loop joins can be **better** than soft-merge joins and hash joins.


### Index-based
[[2_Indexing#Indexes|Indexes]] can support queries such as `attribute = value` and `attribute > value`.

Indexes are **better than table scan** in situations where queries only target the index, such as $\pi_{A}(\sigma_{A>v}(R))$, where the raw data is not required.

If we do need the raw data, $\sigma_{A>v}(R)$, indexes need to follow the B+ tree to fetch the raw data. In this case, **table scan can be better**, depending on the number of rows in a block.

**Index nested-loop joins** utilize indexes while finding the correct row of $S$ to join in $R$, for $R\bowtie_{R.A=S.B}S$

```
for each block BR in R:
	for each r in BR:
		use index on S.B to get s where s.B = r.A
```

\# of I/O needed is $B(R)+|R|\cdot \text{index lookup}$ with memory required 3.


### Sorting-based
**External merge sort** allows the merge sort algorithm to run without requiring the whole table $R$ to fit in memory.
- First run: read $M$ out of $R$ blocks at a time, and sort each $M$
- Subsequent run: merge $M-1$ blocks from the previous run
- Final run: produces sorted table

The number of runs is $\left\lceil \log_{M-1} \left\lceil \dfrac{B(R)}{M} \right\rceil \right\rceil+1$

\# of I/O is roughly $O(B(R)\times \log_{M}B(R))$ with $M$ memory required.


**Soft-merge joins** sort $R$ and $S$ by their join attributes, for $R\bowtie_{R.A=S.B}S$. This only works with equality joins.

```
r = first in R
s = first in S

while next(R) != null or next(S) != null:
	if r.A > s.B:
		s = next(S)
	else if r.A < s.B:
		r = next(R)
	else:
		output matching tuples
		r = next(R)
		s = next(S)
```

\# of I/O required is $\text{sort}+2B(R)+2B(S)$. The worse case is $B(R)\cdot B(S)$, where everything joins.

Soft-merge joins can be improved by combining join with the merge phase of merge sort. Run sort/merge until there is fewer than $M$ blocks for $R$ and $S$, then merge-join the result streams as they are generated.

If we can complete in two passes, \# of I/O required is only $3(B(R)+B(S))$, with memory required roughly $M>\sqrt{ B(R)+B(S) }$. 


### Hash-based
**Hash joins**, like Soft-merge joins, also only work with equality joins. It partitions $R$ and $S$ by their join attributes (into their hash values), and if $r.A$ and $s.B$ are in different partitions, they don't join.
- Use the same hash function on the join attributes of $R$ and $S$, split into $M-1$ partitions
- Read partitions of $R$, and stream partitions of $S$ to compare

If we can complete in two passes, \# of I/O required is only $3(B(R)+B(S))$, with memory required roughly $M>\sqrt{ B(R)}+1$. The memory required for hash join is **lower than soft-merge joins**.

Always pick $R$ to be the smaller relation.



