Lecture 15

## Negative lengths on edges
[[2_Dijkstras Algorithm#Dijkstra's algorithm|Dijkstra's algorithm]] constructs the shortest path from $s\to v$ going through nodes that are *closer* than $v$.

In this graph, however, with a negative edge length:
![[Screenshot 2026-11-16 at 11.58.10 AM.png|250]]

The shortest path from $S\to A$ is $\boxed{ S\to B\to A }$ with the total distance of $2$.

Using our [[2_Dijkstras Algorithm#Alarm Clock Algorithm|alarm clock algorithm]], we would discover $A$ at $T=3$ before discovering $B$ at $T=4$, and therefore we will conclude that $S\to A$ is a shorter path.

Dijkstra's algorithm **does not work** with negative edge lengths. It either overestimates the distance, or is exactly correct. It updates nodes by:

```
if dist(v) > dist(u) + l(u,v):
	dist(v) = dist(u) + l(u,v)
```

one node at a time, as they are discovered.

### Bellman-Ford algorithm
We can slightly modify the update procedure as:

```
function update( (u,v) ∈ E ):
	dist(v) = min( dist(v), dist(u) + l(u,v) )
```

This modified update:
- gives correct distance from $s$ to $v$, if `dist(u)` is properly set
- will never make `dist(v)` too small

All edges are updated $|V|-1$ times, resulting in the $O(|V|\cdot |E|)$ procedure called the **Bellman-Ford algorithm**. 

```
function Bellman-Ford(G, l, s):
	for all v ∈ V:
		dist(v) = ∞
		prev(v) = null
		
	dist(s) = 0
	
	repeat |V| - 1 times:
		for all e ∈ E:
			update(e)
```

This algorithm works on graphs with negative edges, but **not with negative cycles**.

### Negative cycle
The Bellman-Ford algorithm does not work with a graph with negative cycles. For example, in this graph:

![[chart11.png|450]]

There is a cycle $A\to B\to C\to A$ that includes a negative edge $-6$.

Here, the shortest path from $A$ to $C$ is:
- **5**: going $A\to B\to C$
- **4**: going $A\to B\to C\to A\to B\to C$
- **3**: going round another time
- **2**
- **1**
- **0**
- **-1**
- ...

The value can be arbitrarily low, depending on how many times we go around the cycle. As the Bellman-Ford algorithm keeps updating the distances, the values keep getting reduced.

This means that the Bellman-Ford algorithm can **discover negative edges**. After running $|V|-1$ times, we can run the algorithm **another time**, then:
$$
\text{some dist}()\text{ value reduced} \iff \text{graph has negative cycle}
$$

