Lecture 14

## Breadth-First Search
BFS, opposite of [[2_Undirected DFS#Depth First Search for Undirected Graphs|DFS]], helps us find the **shortest paths** in a [[1_Graphs#Graphs|graph]] between two nodes.

### Distance
The **distance** between two nodes is the length of the **shortest path** between them.

If the two nodes are not [[2_Undirected DFS#Connectivity|connected]], then the distance is $\infty$.

While [[2_Undirected DFS#Depth First Search for Undirected Graphs|DFS]] identifies nodes **reachable** from a start node, it doesn't identify the **shortest path**.

### Implementation
Use a **FIFO queue** (instead of stack in DFS). 

Using this graph starting from $S$:
![[Screenshot 2026-11-04 at 10.47.15 AM.png|400]]

- We **visit** $S$, and add all of its neighbours to the queue $A$, $C$, $D$, $E$
- The queue: $[A,C,D,E]$
- **Dequeue** the first node in the queue, in this case $A$. **Visit** $A$ and add all of its neighbours *not already* in the queue to the queue $B$
- The queue: $[C,D,E,B]$
- **Dequeue** the first node in the queue $C$, visit $C$, it has no neighbours not already in the queue
- The queue: $[D,E,B]$
- Repeat for the rest

This is the BFS graph. Each layer shares the **same distance** to the root node.

![[Screenshot 2026-11-04 at 10.51.20 AM.png|350]]

BFS runs in $O(|V|+|E|)$ linear time.

### Comparison to DFS

|                                 | DFS                  | BFS                                       |
| ------------------------------- | -------------------- | ----------------------------------------- |
| **Search**                          | Deep                 | Shallow, broad                            |
| **Finds**                           | Connected components | Shortest paths to nodes                   |
| **Data Structure**                  | Stack (LIFO)         | Queue (FIFO)                              |
| **Restarts (many trees in forest)** | Yes                  | No (no shortest path = $\infty$ distance) |

