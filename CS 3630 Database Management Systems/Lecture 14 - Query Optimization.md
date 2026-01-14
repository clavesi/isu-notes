---
tags:
  - Notes
  - CS3630
---
# Query Optimization
A user query is expressed using SQL or other languages, ideally natural languages. A parsed query is essentially treated as a _relational algebra_ expression.
- Selection ($\sigma$)
- Join ($\bowtie$)
- Project ($\Pi$)
- Union, Intersection and Difference, Cross Product

A __query optimizer__
- enumerates the possible plans to evaluate expression
- selects a small subset of these plans and estimate their cost

An SQL query is parsed into a collection of _query blocks_ and these are optimized one block at a time
- A query block is an SQL query with no nesting and exactly one `SELECT` clause and one `FROM` clause and at most one `WHERE` clause, etc.
Nested blocks are usually treated as calls to a subroutine, made once per outer tuple. This is an over-simplification, but serves for now.

_Example_:
```sql
Sailors(sid, sname, rating, age)
Boats(bid, bname, color)
Reserve(sid, bid, day)

-- Find the name of sailors who reserve a boat with bid=100 and rating > 5

SELECT S.sname
FROM Reserves R, Sailors S
WHERE R.sid=S.sid AND R.bid=100 AND S.rating > 5
```
$$\Pi_{\text{sname}}(\sigma_{\text{bid}=100\land\text{rating}>5}(\text{Reserve}_{\bowtie_{\text{sid=sid}}}\text{Sailors}))$$
This can be made into a Relational Algebra (RA)-Tree
![[relationalalgebratree.png]]
Problems:
- Which access method should be used for each operation?
- Which plan should be used?

Evaluation Plan:
- An extended RA-tree with annotations that indicate the access and/or implementation method
![[ratreeannotated.png]]

There are usually many plans. Which one is the best?
![[raannotatedmultipleplans.png]]
This is where _query optimization_ comes into play!
## Relational Algebra Equivalences
Selections
$$
\begin{align}
\sigma_{c_{1}\land\dots \land c_{n}}(R) &\equiv \sigma_{c_{1}}(\dots \sigma_{c_{n}}(R)) &\quad(\text{Cascade}) \\
\sigma_{c_{1}}(\sigma_{c_{2}}(R)) &\equiv \sigma_{c_{2}}(\sigma_{c_{1}}(R)) &\quad(\text{Commute})
\end{align}
$$
Projections
$$\pi_{a_{1}}(R)\equiv \pi_{a_{1}}(\dots(\pi_{a_{n}}(R))) \quad (\text{Cascade})$$
Joins
$$
\begin{align}
R \bowtie (S \bowtie T) &\equiv (R\bowtie S)\bowtie T &\quad(\text{Associative}) \\
(R\bowtie S) &\equiv (S\bowtie R)&\quad(\text{Commute})
\end{align}
$$

Some more equivalences to explore
$$
\begin{align}
\sigma_{c\land c'}(R) &= \sigma_{c}(\sigma_{c'}(R))=\sigma_{c}(R) \cap \sigma_{c'}(R) \\
\sigma_{c\lor c'}(R) &= \sigma_{c}(R) \cup \sigma_{c'}(R) \\
\sigma_{c}(R\bowtie S) &= \sigma_{c}(R)\bowtie S
\end{align}
$$

- A projection commutes with a selection that only uses attributes retained by the projection
- Selection between attributes of the two arguments of a cross-product converts cross-product to a join
- A selection on just attributes of $R$ commutes with $R\bowtie S$ (i.e. $\sigma(R\bowtie S)\equiv \sigma(R)\bowtie S$)
- Similarly, if a projection follows a join $R\bowtie S$, we can "push" it by retaining only attributes of $R$ (and $S$) that are needed for the join or are kept by the projection.
## Query Optimization
We have two main issues
1. For a given query, what plans are considered? Search space is huge
2. How to estimate the cost of a plan?
Solutions:
- Ideally: find best plan
- Practically: avoid worst plans

For example, the IBM System R Optimizer (1979) is the most widely used currently, working well for <10 joins.
Cost estimation
- Statistics, maintained in system catalogs, used to estimate cost of operations and result sizes
- Considers combination of CPU and I/O costs
Plan Space:
- Only the space of _left-deep plans_ is considered
	- Left-deep plans allow output of each operator to be _pipelined_ into the next operator without storing it in a temporary relation
- Cartesian products avoided

So how do we go about optimizing? Given a plan, we need to
- _Estimate cost_ of each operation in plan tree
	- Use the information recorded in statistics and system catalogs
	- Depends on input cardinalities
	- We've already discussed how to estimate the cost of operations (sequential scan, index scan, joins, etc.)
- _Estimate size of result_ for each operation in tree
	- Use information about the input relations
	- For selections and joins, assume independence of predicates

### System Catalogs
For each relation:
- name, filename, file structure (e.g. heap file)
- attribute name and type, for each attribute
- index name, for each index
- integrity constraints
For each index
- structure (e.g. B+-tree) and search key fields
For each view:
- view name and definition
- Plus statistics, authorization, buffer pool size, etc.
Catalogs themselves are stored as relations!

The statistics stored in catalog are
- Cardinality
	- Number of tuples/rows `NTuples(R)` for each relation $R$
- Size
	- Number of pages `NPages(R)` for each relation $R$
- Index Cardinality
	- Number of distinct key values `NKeys(I)` for each index $I$
- Index Size
	- Number of pages `INPages(I)` for each index $I$
	- For example, for a B+-tree index, we take the number of leaf pages to be the index size
- Index Height
	- Number of non-leaf levels `IHeight(I)` for each tree index $I$
- Index Range
	- The minimum present key value `ILow(I)` and the maximum present key value `IHigh(I)` for each index $I$
These statistics are periodically updated.
### Size Estimation and Reduction Factors
Consider a query block
```sql
SELECT attribute list
FROM relation list
WHERE term1 AND ... AND termk
```
- Maximum number of tuples in result is the product of the cardinalities of relations in the `FROM` clause.
- __Reduction factor (RF)__ associated with each _term_ reflects the impact of the term in reducing result size.
- $\text{Result cardinality} = \text{max \# tuples} \cdot \text{product of all RFs}$
	- Implicit assumption that terms are independent
	- Term col=value has RF 1/NKeys(I), given index I on col
	- Term col1=col2 has RF 1/MAX(NKeys(I1), NKeys(I2))
	- Term col>value has RF (High(I)-value)/(High(I)-Low(I))
### Optimization Strategies
1. Move `SELECT`s and `PROJECT`s as far down as possible
2. Among the `SELECT`s , order them such that the lowest selectivity factor is performed first
3. Among Joins, order them such that the join with the lowest join selectivity factor is performed first

_Example_:
```sql
EMPLOYEE(EMNUM, EMNAME, BDATE)
PROJECT(PNUM, PNAME)
WORKSON(ENO, PNO) where ENO is a FK to EMPLOYEE(EMNUM) and PNO is a FK to PROJECT(PNUM)

SELECT EMNAME
FROM EMPLOYEE, PROJECT, WORKSON
WHERE PNAME='Database'
AND PNUM=PNO
AND EMNUM=ENO
AND BDATE>'1965
```
![[optimizationexamplestep1.png]]

1. First, move `SELECT`s down
![[optimizationexamplestep2.png]]

2. Replace $\sigma-\times$ by $\bowtie$
![[optimizationexamplestep3.png]]

3. Move `PROJECT`s down
![[optimizationexamplestep4.png]]

Next, we consider different join costs
`(Employee join Workson) join Project`
`Employee join (Workson join Project)`
## Join Optimization
Consider just three relations, $R,S,T$. The different ways to join these are
$$
\begin{align} \\
\text{Form 1:}\\
(R\bowtie S) \bowtie T &\qquad (S\bowtie R) \bowtie T\\
(R\bowtie T) \bowtie S &\qquad (T \bowtie R) \bowtie S\\
(S\bowtie T) \bowtie R &\qquad (T\bowtie S) \bowtie R \\
\\
\text{Form 2:}\\
R \bowtie (S \bowtie T) &\qquad R \bowtie (T \bowtie S) \\
S \bowtie (R \bowtie T) &\qquad S \bowtie (T \bowtie R) \\
T \bowtie (R \bowtie S) &\qquad T \bowtie (S \bowtie R)
\end{align}
$$

Given $n$ relations, what is the total number of plans?
- It's $n!$
The number of different join orderings of $n$-relations is exponentially large. The number of _possible_ join trees to consider is just way too long as a result. We need to reduce the search space.

The fundamental decision in IBM's System R: __only left-deep join trees__ are considered.
- As the number of joins increases, the number of alternative plans grows rapidly, we need to restrict the search space
- Left-deep trees allow us to generate all fully pipelined plans
	- Intermediate results are not written to temporary files
![[optimizationleftdeepjoinplan.png]]

This cuts down the number of options from our three way join
![[optimizationthreewayjoin.png]]

Enumeration of Left-Deep Plans
- Left-deep plans differ only in the order of relations, the access method for each relation, and the join method for each join
- Enumerated using $N$ passes (if $N$ relations joined)
	- Pass 1: Find best 1-relation plan for each relation
	- Pass 2: Find best way to join result of each 1-relation plan (As outer) to another relation (All 2-relation plans)
	- Pass N: Find best way to join result of a (N-1)-relation plan (as outer) to the Nth relation (All N-relation plans)
- For each subset of relations, retain only:
	- Cheapest plan overall, plus
	- Cheapest plan for each _interesting order_ of the tuples
- In spite of pruning plan space, this approach is _still exponential_ in the number of tables
- `ORDER BY, GROUP BY, aggregates`, etc. all handled as a final step, using either an "interestingly ordered" plan or an additional sorting operator
## Summary
- Two parts to optimize a query
	- Consider a set of alternative plans, typically, left-deep plans only
	- Must estimate cost of each plan that is considered
		- Must estimate size of result and cost for each plan node
		- Key issues: Statistics, indexes, operator implementations
- Single-relation queries
	- All access paths considered, cheapest is chosen
	- Issues:  Selections that match index, whether index key has all needed fields and/or provides tuples in a desired order
- Multiple-relation queries
	- All single-relation plans are first enumerated
		- Selections/projections considered as early as possible
	- For each 1-relation plan, all ways of joining another relation are considered
	- For each 2-relation plan that is `retained’, all ways of joining another relation are considered, etc.