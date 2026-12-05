Lectures 19-20

## Aligning Problem
Suppose we are aligning two DNA strands. DNA can only contain 4 letters: A C G T. A mutated DNA, compared to the reference, may have some removed, added, or mismatched letters.

For example, in these strands $v$ and $w$, many elements from both $v$ and $w$ need to be shifted so that the common parts align:

![[chart24.png|600]]

The resulting $(v_{i},w_{j})$ that matches are: $(2,1),(3,3),(4,5),(6,6),(8,7)$.

Notice that 
- each $v_{i}$ is increasing: $2<3<4<6<8$
- each $w_{j}$ is increasing: $1<3<5<6<7$

Formally in this aligning problem, we are given two sequences:
$$
\begin{align}
v=v_{1},v_{2},\dots,v_{m} &  & w=w_{1},w_{2},\dots,w_{n}
\end{align}
$$
The **longest common subsequence** of $v$ and $w$ is a sequence of positions in:
$$
\begin{align}
1\leq i_{1}<i_{2}<\dots<i_{t}\leq m &  & 1\leq j_{1}<j_{2}<\dots<j_{t} \leq n
\end{align}
$$
such that $v$ at index $i_{t}$ **equals** to $w$ at index $j_{t}$, and $t$ is **maximal** (longest).

### Using a grid
This problem can be represented as a **grid**. The path that we take is the ordered pair of vertices in each step of the aligned sequences.

For example, using the aligned sequences from above, representing as a grid:

![[chart25.png|600]]

![[Screenshot 2026-12-04 at 7.32.30 PM.png|400]]

We can use the [[2_Longest Path in Graphs#Manhattan Tourist Problem|Manhattan Tourist]] algorithm to **maximize** the matches.

Essentially, the **diagonal edges** are point to the point where there is a match. We will use the Manhattan Tourist algorithm to go from source to sink, while maximizing the **number of diagonal edges** as score.

![[Screenshot 2026-12-04 at 7.41.23 PM.png|400]]

The length of $\text{LCS}(v_{i},w_{j})$ is then computed by:
$$
s_{i,j}=\max \begin{cases}
s_{i-1,j} \\
s_{i,j-1} \\
s_{i-1,j-1}+1 & \text{if }v_{i}=w_{i}
\end{cases}
$$

Every path from source to sink is a **valid alignment** (optimal or not). For example, we may pick another path that produces this alignment (in this case, they have the same total matches):

![[chart26.png|600]]

In the dynamic programming, apart from storing the score $s$ for each node, we also want to store the **direction** (which edge brought us to this node with score $s$), so that we can **backtrack** and return the optimal path.

```
function LCS(v,w):
	s(i,0) = 0 for all i in (1..n)
	s(0,j) = 0 for all j in (1..m)
	
	for i in (1..n):
		for j in (1..m):
			s(i,j) = max(
				s(i-1,j),
				s(i,j-1),
				s(i-1,j-1) if v(i) = w(j)
			)
			
			if s(i,j) is first option: b(i,j) = UP
			if s(i,j) is second option: b(i,j) = LEFT
			if s(i,j) is third option: b(i,j) = UPLEFT
	
	return (s(n,m), b)
```

This takes $O(nm)$ time to fill the dynamic programming matrix, due to the double for loop.

> [!tip] Edit Distance
> The *Hamming Distance* is the difference between two sequences, comparing the same indices. $\text{ATAT}$ and $\text{TATA}$ have a hamming distance of $4$ since nothing matches letter by letter.
> 
> The *Edit Distance* is the minimum number of elementary operations (insert, delete, substitute) required to turn one sequence into another. $\text{ATAT}$ and $\text{TATA}$ have an edit distance of $2$ since we can remove the first letter from the first sequence ($\text{TAT}$) and the last letter from the second sequence ($\text{TAT}$).

### Adding penalty
We can modify the [[3_Global Alignment#Aligning Problem|aligning problem]] to add **penalties** to mismatches and *indel*s (insertion and deletion).

Here, we are adding $+1$ reward for a match, $-\mu$ penalty for a mismatch, and a $-\sigma$ penalty for an indel.

The total alignment score will be:
$$
\text{matches}-\mu(\text{mismatches})-\sigma(\text{indels})
$$

Using the algorithm:
$$
s_{i,j}=\max \begin{cases}
s_{i-1,j}-\sigma \\
s_{i,j-1}-\sigma \\ 
s_{i-1,j-1}-\mu & \text{if }v_{i}\neq w_{i}\\
s_{i-1,j-1}+1 & \text{if }v_{i}=w_{i}
\end{cases}
$$
We may move diagonally down *anyway* if it is not a match and count the difference as a **mismatch** instead of indels, depending on the $\mu$ and $\sigma$ penalty.

### Scoring Matrices
We can generalize the idea of scoring further and rely less on hardcoding. 

For a sequence length $m$ and a sequence length $n$, create a $(m+1)\times (n+1)$ matrix. The $+1$ is to include the indel ($-$).

The algorithm will lookup the scoring matrix on **each step of the path**.

If we create a **scoring matrix** $\delta$ based on the system above, we will end up with this matrix:
![[chart27.png|300]]

The algorithm will call:
$$
s_{i,j}=\max \begin{cases}
s_{i-1,j}+ \delta(-,w_{j})\\
s_{i,j-1}+ \delta(v_{i},-) \\ 
s_{i-1,j-1}+ \delta(v_{i},w_{j})
\end{cases}
$$

This allows us to assign different score/penalty to each specific difference. For DNA cases, **use biological evidence** to create a scoring matrix. One mismatch may have more effect than others.

### Gap Penalty
If we penalize an indel by $-\sigma$ each time, the algorithm could prefer **more smaller gaps**, rather than having fewer larger gaps.

We can account for this issue by adding a **gap opening penalty**. The score for a gap of length $x$ is:
$$
-(\rho + \sigma x)
$$
where $\rho$ is the gap opening penalty.

Extending an already open gap will be penalized less than opening a new gap.

This requires adding many edges to the edit graph, increasing the complexity from $O(n^{2})$ to $O(n^{3})$. This can be remedied by adding **layers** to the Manhattan graph.

![[Screenshot 2026-12-05 at 4.02.35 PM.png|500]]

The main level does the normal scoring for matches and mismatches, and when there is a gap, there is a $-\rho$ cost to **move to another level** (*jumping penalty*), then $-\sigma$ for extending within the gap.
- The upper level handles gaps in $w$ (vertical edges)
- The lower level handles gaps in $v$ (horizontal edges) 

This method brings the time complexity back to $O(n^{2})$.

$$
s^{\downarrow}_{i,j}=\max \begin{cases}
s^{\downarrow}_{i-1,j}-\sigma & \text{extend gap in upper} \\
s_{i-1,j}-(\rho+\sigma) & \text{open gap from main}
\end{cases}
$$

$$
s^{\rightarrow}_{i,j}=\max \begin{cases}
s^{\rightarrow}_{i,j-1}-\sigma & \text{extend gap in lower} \\
s_{i,j-1}-(\rho+\sigma) & \text{open gap from main}
\end{cases}
$$

$$
s_{i,j}=\max \begin{cases}
s_{i-1,j-1}+ \delta(v_{i},w_{j}) & \text{match/mismatch} \\
s^{\downarrow}_{i,j} & \text{end indel from upper} \\
s^{\rightarrow}_{i,j} & \text{end indel from lower}
\end{cases}
$$

