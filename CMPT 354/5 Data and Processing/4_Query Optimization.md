Lecture 17

## Query Planning
As a query goes through the DBMS, it passes through
- **Parser**: turn the query text into a *parse tree*
	- detects syntax errors
- **Validator**: turn the parse tree into a *logical plan*, similar to [[3_Relational Algebra#Relational Algebra|relational algebra]]
	- detects semantic errors (nonexistent table/column, type mismatch, no privilege)
	- expands `*` and [[9_Views#Views|view]] definitions
- **Optimizer**: turn the logical plan into a *physical plan*, which [[3_Query Processing#Query Processing Algorithms|processing algorithm]] to use
	- picks the best physical plan per situation, the goal is not to pick the optimal plan, but to avoid horrible ones
- **Executor**: executes the physical plan, and provides the result

![[Screenshot 2026-12-05 at 5.50.54 PM.png|200]]

### Relational algebra equivalences
The query **optimizer** can apply these equivalences to find a cheaper logical plan
- Join reordering: $\times$ and $\bowtie$ are associative and commutative (e.g. $S\bowtie (R\bowtie T) = (S\bowtie R)\bowtie T$)
- Join definition: $\sigma_{p}(R\times S)=R\bowtie_{p} S$
- Merge/split selections: $\sigma_{p_{1}}(\sigma_{p_{2}}R)=\sigma_{p_{1} \land p_{2}}R$
- Merge/split projections: $\pi_{L_{1}}(\pi_{L_{2}}R)=\pi_{L_{1}}R$ if $L_{1}\subseteq L_{2}$
- Push/pull selections: $\sigma_{p\land p_{r}\land p_{s}}(R\bowtie_{p'}S)=(\sigma_{p_{r}}R)\bowtie_{p\land p'}(\sigma_{p_{s}}S)$ where:
	- $p_{r}$ only involves $R$ columns
	- $p_{s}$ only involves $S$ columns
	- $p$ and $p'$ involve both $R$ and $S$ columns
- Push projections: $\pi_{L}(\sigma_{p}R)=\pi_{L}(\sigma_{p}(\pi_{LL'}R))$, where
	- $L'$ is referenced by $p$ that are not in $L$

We want to push selections/projections **down as much as possible**, to reduce the size of immediate results. In some cases, this can be more expensive.

Avoid cross product, and **join smaller relations first**, to reduce the size of immediate results. In some cases, size depends on join selectivity too.


---
## Cost Estimation
We need the size of intermediate results to estimate the costs required for a physical plan.

### Equality
Selecting $Q:\sigma_{A=v}R$. Assume that values of $A$ are uniformly distributed in $R$, and values of $Q$ are uniformly distributed over all $A$ values. Then:
$$
|Q|\approx \dfrac{|R|}{|\pi_{A}R|}
$$
and the selectivity factor of $(A=v)$ is $1/|\pi_{A}R|$.

### Conjunctive 
Selecting $Q:\sigma_{A=u\land B=v}R$. Assume that $(A=u)$ and $(B=v)$ are independent. Then:
$$
|Q|\approx \dfrac{|R|}{|\pi_{A}R|\cdot |\pi_{B}R|}
$$

### Negated
Selecting $Q:\sigma_{A\neq v}R$, then:
$$
|Q| \approx |R|\cdot \left( 1-\dfrac{1}{|\pi_{A}R|} \right) 
$$
and the selectivity factor of $\lnot p$ is $(1-\text{selectivity factor of }p)$

### Disjunctive
Selecting $Q:\sigma_{A=u\lor B=v}R$, then:
$$
|Q|\approx |R|\cdot \left( \dfrac{1}{|\pi_{A}R|}+\dfrac{1}{|\pi_{B}R|}-\dfrac{1}{|\pi_{A}R|\cdot|\pi_{B}R|} \right) 
$$
due to Inclusion-Exclusion principle.

### Range
Selecting $\sigma_{A>v}R$, we don't have enough information to estimate. 

With:
- Highest $A$ value be $\text{high}(A)$
- Lowest $A$ value be $\text{low}(A)$

Then:
$$
|Q|\approx |R|\cdot \dfrac{\text{high}(A)-v}{\text{high}(A)-\text{low}(A)}
$$

In practice, sometimes the second highest and lowest are used instead.