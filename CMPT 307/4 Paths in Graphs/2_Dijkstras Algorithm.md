Lectures 14 & 15

## Lengths on edges
While [[1_Breadth-First Search#Breadth-First Search|BFS]] assumes that all edges are of equal length, in real life, many edges have **different lengths**. Dijkstra's algorithm requires these edge lengths to be **positive**.

For example, if we let cities be nodes, the edge lengths are the **distances** between the cities.

For an edge $e=(u,v)$, the edge length is denoted with $l(u,v)$ or $l_{uv}$.

### Using BFS
We can modify a graph with variable edge lengths to use BFS. We can split the edge lengths into **many edges** of equal length.

For example, in this graph:
![[Screenshot 2026-11-04 at 11.12.39 AM.png|400]]

We can use *dummy nodes* to split up the edges.
![[Screenshot 2026-11-04 at 11.14.24 AM.png|450]]

Now, the edge lengths are all equal, and BFS can be used to find any two nodes on the graph.

While this works, it offers bad efficiency for large edge lengths.

### Alarm Clock Algorithm
From this graph:

![[Screenshot 2026-11-16 at 10.42.05 AM.png|200]]

Imagine it takes 1 unit of time to **advance** 1 node. Starting from node $S$:
- We "set an alarm" at $T=100$ to discover node $A$, and $T=200$ to discover node $B$
- Once we hit $A$ at $T=100$, we discover another path to node $B$ with total time $T=150$, which is earlier than the alarm clock we set for $B$ earlier. We update the alarm of $B$ to $T=150$
- As more nodes and paths are discovered by BFS, more alarms get updated

### Dijkstra's algorithm
To implement this system of alarms, we can use a **priority queue** $H$, maintaining a set of nodes and their corresponding "values" (in this case, alarm times). This is usually done with a heap.

The priority queue must support these operations:
1. `insert`: adds a new node to $H$
2. `decreasekey`: decreases the key value of a particular node in $H$, update $H$
3. `deletemin`: returns the element with the smallest key value and remove from $H$
4. `makequeue`: builds a priority queue out of the given nodes with the given key values

Operations 1 and 2 let us **set the alarms**, and operation 3 lets us know **which one to go off**.

Putting it all together, we get the Dijkstra's algorithm. 
- It takes the graph $G=(V,E)$, the edge lengths $l$, and the start node $s \in V$. 
- It outputs all nodes reachable from $s$, and their shortest distances to $s$ in the set `dist(s)`.

```
function Dijkstra(G, l, s):
	dist(s) = 0
	
	for all v ∈ V:
		dist(v) = ∞
		prev(v) = null
	
	H = makequeue(V) using distance values
	
	while H is not empty:
		u = deletemin(H)
		for all (u, v) ∈ E:
			if dist(v) > dist(u) + l(u,v):
				dist(v) = dist(u) + l(u,v)
				prev(v) = u
				decreasekey(H, v)
```

`prev(u)` holds the node immediately before $u$ on the shortest path from $s\to u$. 

The runtime of Dijkstra's algorithm is structurally **identical** to BFS, but the priority queue operations are **more expensive than constant**. 
- `makequeue` operation `insert`s at most $|V|$ nodes
- `deletemin` is done $|V|$ times
- `insert` and `decreasekey` are done $O(|V|+|E|)$ times

The runtime is dependent on the **implementation** of priority queue. A simple binary heap takes running time:
$$
O((|V|+|E|)\cdot \log|V|)
$$

