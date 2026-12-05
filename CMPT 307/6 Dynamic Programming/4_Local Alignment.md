Lecture 20

## Local Alignment
While the [[3_Global Alignment|Global alignment]] finds the longest path between 2 **entire sequences** in the edit graph, **Local alignment** finds the longest path between **arbitrary vertices**.

For example, these two sequences may not be very similar using global alignment:
![[Screenshot 2026-12-05 at 3.35.24 PM.png|600]]

However, using local alignment to contain where we are looking for, we find a very similar segment:
![[Screenshot 2026-12-05 at 3.36.07 PM.png|600]]

The local alignment targets a specific segment to compare. In the edit graph, these two sequences may look like this:
![[Screenshot 2026-12-05 at 3.38.05 PM.png|600]]

The local alignment problem outputs **alignment of substrings** of $v$ and $w$, whose alignment score is **maximum** among all possible alignment of all possible substrings.

There are many possibilities. In a grid of $n\times n$, there are $n^{2}$ vertices that can be a source, then for each source, computing alignment takes $O(n^{2})$ time. This algorithm will have a runtime $O(n^{4})$.

### Free rides
Instead, we can modify the edit graph to run the global alignment algorithm.

Add **zero weight edges** (*free rides*) from the start vertex $(0,0)$ to every node in the graph. Now, the global alignment algorithm has a choice to "skip" to any node, essentially making that node a source. 

![[Screenshot 2026-12-05 at 3.46.12 PM.png|300]]

Using this method, we achieve local alignment using the global alignment runtime.
$$
s_{i,j}=\max \begin{cases}
0 \\
s_{i-1,j}+ \delta(-,w_{j})\\
s_{i,j-1}+ \delta(v_{i},-) \\ 
s_{i-1,j-1}+ \delta(v_{i},w_{j})
\end{cases}
$$
