Lecture 15

## Priority queue implementations
The running time of [[2_Dijkstras Algorithm#Dijkstra's algorithm|Dijkstra's algorithm]] is dependent on the implementation of priority queue.

### Array
Using an **unordered array** of key-values for elements in $H$, initialize all values to $\infty$.
- `insert` and `decreasekey` take constant $O(1)$ time
- `deletemin` requires linear time to scan through all elements $O(|V|)$

In total, with $|V|$ `deletemin` calls and $(|V|+|E|)$ `insert`/`decreasekey` calls, it sums to
$$
O(|V|^{2})
$$

### Binary heap
Store elements in a **complete binary tree**, fill elements from left to right before starting a new level.

Enforce a constraint that the key-value of any node is $\leq$ its children.

- `insert` place the new element in the **bottom of the tree**, and "bubble up" (***propagate up*** until constraints are met). The number of swaps is at most the height of the tree $O(\lfloor \log_{2} n \rfloor)$ with $n$ elements
- `deletemin` returns the root node and delete it. Put the last node in the tree (bottom right) as the new root, then "sift down" (***propagate down*** until constraints are met). This takes $O(\log n)$ time

A binary tree can be represented as an **array**, going left to right, row by row.
- Any node $j$ has parent $\lfloor j/2 \rfloor$
- Any node $j$ has children $2j$ and $2j+1$

### d-ary heap
Same idea as the binary heap, but using $d$ as the branching factor. Each node has $d$ children. The height of the tree is now $\log_{d}n$, and:
$$
\Theta(\log_{d}n)=\Theta \left( \dfrac{\log n}{\log d}\right) 
$$
, therefore, `insert` is speeded up by a factor of $\Theta(\log d )$.

`deletemin`, however, takes longer $O(d\log_{d}n)$.

A d-ary tree can also be represented as an **array**
- Any node $j$ has parent $\lfloor  (j-1)/d \rfloor$ (prove with induction)
- Any node $j$ has children $(j-1)d+2$, $(j-1)d+3$, $\ldots$, $\min (n,(j-1)d+d+1)$

