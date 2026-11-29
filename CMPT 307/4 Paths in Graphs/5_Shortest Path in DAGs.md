Lecture 16

## Shortest Path in DAGs
While the [[2_Dijkstras Algorithm#Dijkstra's algorithm|Djikstra's algorithm]] handles all graphs with non-negative edge lengths, there is a **linear time algorithm** to handle [[3_Directed DFS#Directed Acyclic Graphs|directed acyclic graphs]] (no cycles).

In a [[3_Directed DFS#Topological sorting algorithm|topological sort]], **no arrows point backwards**. We can linearize the DAG, then visit the sorted nodes and update the edges. Use the update algorithm from the [[4_Bellman-Ford Algorithm#Bellman-Ford algorithm|Bellman-Ford algorithm]].

This does not require edge lengths to be positive. We can also use this algorithm to find *the longest path* by **negating** all lengths.

```
function DAG-shortest-path(G, l, s):
	dist(s) = 0
	
	for all v ∈ V:
		dist(v) = ∞
		prev(v) = null
		
	linearize(G)
	
	for each u ∈ V in linearized order:
		for all (u,v) ∈ E:
			update(u,v)
```

using the update function:
```
function update( (u,v) ∈ E ):
	dist(v) = min( dist(v), dist(u) + l(u,v) )
```

