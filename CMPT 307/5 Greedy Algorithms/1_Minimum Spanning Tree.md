Lectures 16-17

## Minimum Spanning Tree
A **tree** is an [[2_Undirected DFS#Depth First Search for Undirected Graphs|undirected]], [[2_Undirected DFS#Connectivity|connected]], and **acyclic** graph. 
- A tree with $|V|$ nodes has $|V|-1$ edges.
- Any undirected, connected graph with $|V|-1$ edges is a tree (since it must be acyclic).
- Any two nodes in a tree have a **unique path** between them (if there were two paths it would make a cycle).

A minimum spanning tree (**MST**) of an undirected, connected graph contains **all of its vertices**, but only edges that sum to the **lowest possible costs** (weights, edge lengths).

An MST of a graph $G=(V,E)$ with edge lengths (weight) $w_{e}$ is a **tree** $T=(V,E')$ of minimal weight where:
$$
\text{weight}=\sum_{e=E'} w_{e}
$$

For example, in this graph:
![[Screenshot 2026-11-28 at 2.21.26 PM.png|400]]

One such MST is:
![[Screenshot 2026-11-28 at 2.21.51 PM.png|400]]

Notice that by **removing a cycle**, the graph **stays connected**. Removing a cycle cannot disconnect a graph, and therefore the resulting MST must be acyclic.

### Kruskal's Algorithm
A greedy approach for MST. Start with an **empty graph** with all the vertices, then keep adding the next **lightest edge** that doesn't make a cycle.

> [!tip] Greedy strategy
> This algorithm chooses the ***next lightest edge*** to add to the graph. A greedy algorithm is one that makes decisions based on immediate benefits instead of thinking ahead. 
> 
> This can be **optimal** for some algorithms, such as this one in MST. This would not work as well in situations like **chess**, where thinking ahead is required for optimal play.

For example, starting with the same graph as above:
![[Screenshot 2026-11-28 at 2.21.26 PM.png|400]]

We start with an empty graph with all the vertices:
![[chart12.png|400]]

Then in the order of the lowest edge lengths, we add:
- A-C
- C-D
- we don't add A-D because it would make a cycle
- one of \[B-D, B-A, B-C\], suppose we go with B-D
- we don't add B-A because it would make a cycle
- we don't add B-C because it would make a cycle
- C-F
- F-E

We end up with this MST with weight 16:
![[Screenshot 2026-11-28 at 2.21.51 PM.png|400]]

Implementation wise, if we want to add an edge A-B, we check for cycles by ensuring that A and B are in different **connected components**. This is done using [[2_Disjoint Sets#Disjoint Sets|disjoint sets]].

```
function Kruskal(G, w):
	for all v ∈ V:
		makeset(v)
	
	X = { }
	sort E by weight
	for all (u,v) ∈ E in ascending weight order:
		if find(u) ≠ find(v):
			add edge (u,v) to X
			union(u, v)
```

This algorithm uses an $O(|E|\log |E|)$ sorting, $|V|$ `makeset`, $2|E|$ `find`, and $|V|-1$ `union`.

### Cut Property
The cut property justifies Kruskal's algorithm, in the sense that choosing the cheapest edge now won't cause problems later.

Suppose we have two **cuts**. A cut splits the vertices where $S$ is any subset of vertices, and $V-S$ is the rest of the vertices. 

In this example, $S=\left\{ A,B,C,D \right\}$ and $V-S=\left\{ E,F \right\}$
![[chart13.png|400]]

Suppose we have $X$ as a set of **edges** that **do not cross** the cut, and are part (incomplete) of an MST. 
![[chart14.png|400]]

The cut property says that if we add an edge $e$ to $X$, where $e$ is the lightest edge that crosses the cut, then $X$ **remains a part of MST**.
![[chart15.png|400]]

Essentially, if we were on the right track to create an MST, by adding the lightest edge $e$ across the cut, we **remain on the right track** ($X\cup e$ is safe).

This justifies Kruskal's algorithm since the algorithm **gradually merges** connected components with the cheapest edge.

Proof: suppose we ***already*** have a valid MST $T$. This MST must have an edge between the two cuts (since the tree must be connected). We will call this edge $e'$.
![[chart16.png|400]]

If we found the lightest edge across the two cuts to be $e$, that is a different edge than $e'$:
![[chart17.png|400]]

This must create a cycle because we already established that there is another edge crossing the cut. We remove $e'$ to remove the cycle:
![[chart15.png|400]]

Now, we have a new tree $T'$. The weight of this new tree is:
$$
w(T')=w(T)+w(e)-w(e')
$$
Since the new edge $e$ that we added is lightest (no heavier than $e'$), then:
$$
w(T') \leq w(T)
$$
However, since $T$ was already a ***minimum*** spanning tree, it is not possible to find a tree with lower weight. Therefore:
$$
\boxed{ w(T')=w(T) }
$$
and the new tree is also an MST. This proves that at the greedy strategy will produce at least one valid MST.

