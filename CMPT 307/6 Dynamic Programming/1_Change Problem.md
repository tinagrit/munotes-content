Lecture 19

## Change Problem
Splitting an amount of change money $M$ into **fewest possible** number of coins. 

This problem takes input the amount of money $M$ and a descending sorted list of coin/bill values $c=(c_{1},c_{2},\dots,c_{d})$ for $d$ coin/bill types. 

Formally, $c$ is called **denominations**. For example, using circulating Canadian currency, $c=(100,50,20,10,5,2,1,0.25,0.10,0.05)$ and $d=10$.

An algorithm to this problem outputs $d$ integers, the number of coin/bill for each type $i_{1},i_{2},\dots,i_{d}$ where the total value is $M$:
$$
c_{1}i_{1}+c_{2}i_{2}+\dots+c_{d}i_{d}=M
$$
and $i_{1}+i_{2}+\dots+i_{d}$ is minimal (total number of coins/bills).

### Recursive Algorithm
One way to solve this problem is to use [[1_Divide and Conquer#Divide and Conquer Algorithms|recursion]]. 

For example, given coin types 1, 3, and 5,

We can use 1 coin to represent $M$ of 1, 3, and 5. ($\Sigma i$ is the minimum number of coins needed for amount $M$):

![[chart20.png|180]]

To represent 2, 4, 6, 8, and 10, we can use 2 coins:
- $2=1+1$
- $4=3+1$
- $6=5+1$
- $8=5+3$
- $10=5+5$

![[chart21.png|210]]

Then, to represent 7 and 9, we can use 3 coins.
![[chart22.png|210]]

We can treat the 1, 3, and 5 (our coin types) as **base case** with value of 1 (only 1 coin needed), then for any value $M$:
$$
\text{minCoins}(M)=\min \begin{cases}
\text{minCoins}(M-5)+1\\\text{minCoins}(M-3)+1\\\text{minCoins}(M-1)+1
\end{cases}
$$

To generalize this further for any $c$:
$$
\text{minCoins}(M)=\min \begin{cases}
\text{minCoins}(M-c_{1})+1\\\dots\\\text{minCoins}(M-c_{2})+1\\\text{minCoins}(M-c_{d})+1
\end{cases}
$$

```
function minCoins(M, c, d):
	if M=0: return 0
	
	best = infinity
	for i in (1..d):
		if M >= c(i):
			numCoins = minCoins(M-c(i), c, d)
			if numCoins + 1 < best:
				best = numCoins + 1
	
	return best
```

Similar to the recursive algorithm for the [[1_Algorithm#Fibonacci Numbers|Fibonacci sequence]], the optimal combination calculated is **repeated many times** in the recursion tree.

For example, by calling $\text{minCoins}(20, (5,3,1), 3)$ using the algorithm from above, it is clear that many recursive calls are repeated.

![[chart23.png|500]]


### Dynamic Programming Algorithm
In dynamic programming, we **save the table**, like what we've done in the demonstration earlier as we go down the recursive tree.

When we need a value that was previously calculated, we don't need to repeat the calculation. This algorithm has running time $M*d$.

```
function minCoins(M, c, d):
	best(0) = 0
	
	for m in (1..M):
		best(m) = infinity
		for i in (1..d):
			if m >= c(i):
				if best(m-c(i))+1 < best(m):
					best(m) = best(m-c(i))+1
	
	return best(M)
```

In fact, the [[1_Algorithm#Fibonacci Numbers|polynomial Fibonacci algorithm]] is an example of dynamic programming.

