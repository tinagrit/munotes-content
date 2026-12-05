Lecture 19

## Manhattan Tourist Problem
Seeking a path from *source* to *sink*, only travelling East or South (no backtracking), with the **most number of attractions** visited (marked <span style="color:red;">*</span>).

![[Screenshot 2026-12-04 at 6.09.48 PM.png|400]]

For example, in this grid $G$, both blue and yellow paths have the same cost (8 arrows), but the blue path visits more attractions (7 vs 5).

In this problem, using a weighted grid $G$, a source node, and a sink node, we want to find **the longest path**.

More formally, instead of using (<span style="color:red;">*</span>), we can use a [[2_Dijkstras Algorithm|weighted directed graph]]. A [[1_Minimum Spanning Tree#Kruskal's Algorithm|greedy]] approach to this problem is **not optimal**, as shown here.

![[Screenshot 2026-12-04 at 6.17.08 PM.png|400]]

The blue path is the optimal, longest path, but the red path takes the best available path for each step, leading to lower total cost overall.

We can use [[1_Change Problem#Dynamic Programming Algorithm|Dynamic Programming]] to store the **highest cost** (***score***) to each node in the graph, for each step.

Let $s_{i,j}$ be the score for point $(i,j)$, then:
$$
s_{i,j}=\max \begin{cases}
s_{i-1,j}+\text{edge}((i-1,j)\to(i,j)) \\
s_{i,j-1}+\text{edge}((i,j-1)\to (i,j))
\end{cases}
$$
The running time using dynamic programming is $n \times m$ for $n$ by $m$ grid.

If there are diagonal edges, simply add one more edge to the max cases. Formally, for an arbitrary graph:
$$
s_{x}=\max \begin{cases}
s_{y}+\text{edge}(y\to x)\text{ where }y\in \text{Predecessors}(x)
\end{cases}
$$
The running time is $E$ for graph $G(V,E)$.

This algorithm assumes that a predecessor of a node already has its **computed final score** that cannot be updated later. Therefore, the graph **must be a** [[3_Directed DFS#Directed Acyclic Graphs|DAG]].

