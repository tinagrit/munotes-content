Lectures 17-18

## Disjoint Sets
A data structure used in [[1_Minimum Spanning Tree#Kruskal's Algorithm|Kruskal's Algorithm]] containing multiple disjoint sets and supporting these operations:
1. `makeset(x)` creates a set containing only one element `x`
2. `find(x)` returns the set that `x` belongs to
3. `union(x,y)` merges the sets containing `x` and `y`

### Union-by-rank
Store a set in a [[3_Directed DFS#Depth First Search for Directed Graphs|directed]] tree. Each node **points up** towards the root. The root is a *name* or *representative* of the set.

For a node `x`, its parent is `π(x)`. The root node points to itself in a self-loop, so `x = π(x)` if `x` is root.

Each node has a **rank**, which is the height of the sub-tree hanging under that node. We must keep track of each node's rank.

In union-by-rank, `makeset` is $O(1)$, and `find` is proportional to the height of the tree. When we `union`, we want to keep the height of the tree as shallow as possible. `union(x,y)` is done by pointing **the root of** `y` to **the root of** `x`.

![[chart18.png|600]]

```
function union(x,y):
	root_x = find(x)
	root_y = find(y)
	
	if root_x = root_y: return
	
	if rank(root_x) > rank(root_y):
		π(root_y) = root_x
	else if rank(root_x) < rank(root_y):
		π(root_x) = root_y
	else if rank(root_x) == rank(root_y):
		π(root_x) = root_y
		rank(root_y) += 1
```


**Property 1**: for any $x$, `rank(x)` $<$ `rank(π(x))`. The parent node must have a higher rank. Any path up to the root has increasing rank number.

**Property 2**: any root node of rank $k$ has at least $2^{k}$ nodes in its tree. Any internal node was *once a root*, its rank and its descendants have not changed after it was no longer a root.

**Property 3**: for $n$ elements, there are at most $\dfrac{n}{2^{k}}$ nodes in rank $k$. Therefore, $k\leq \log n$, the upper bound on the running time for `find` and `union`.

### Path Compression
With union-by-rank, Kruskal algorithm runs in $O(|E|\cdot \log|V|)$ for sorting the edges and another $O(|E|\cdot \log |V|)$ for `find` and `union`. 

Using path compression, `find` finds the root node like usual, but also points that node directly to the root.
```
function find(x):
	if x ≠ π(x):
		π(x) = find(π(x))
	return π(x)
```

![[chart19.png|600]]

The benefit of this change is shown in the **long term**. By doing an ***amortized time analysis***, looking at sequences of `find` and `union` from empty and determining the average time per operation, the amortized time is barely over $O(1)$ down from $O(\log n)$.

### Amortized Time Analysis
The *amortized time analysis* is different than *average case analysis*, which uses statistical distribution to find the **expected cost**. The *amortized time analysis* is the average of the **upper bound** (worst case) of each specific operation. 

There are 3 methods of performing such amortized time analysis:
1. **Aggregate**: add up all cost of $n$ operations then divide by $n$. For example, if we have many cheap operations before a linear operation, $1+1+1+1+n=n+4$, dividing this by $n$ gives us $O(1)$, even though a linear operation exists.
2. **Potential**: "physicist view", define a function that maps $\text{data structure}\to \mathbb{R}^{+}$ (non negative potential). Can be highly technical, but can make analysis easier.
3. **Accounting**: "banker's view", assign the same "token" to each operation, each operation does not have to spend all the token, save up for expensive operations. Cannot go in debt.


