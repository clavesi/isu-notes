---
tags:
  - Notes
  - CS3630
---
# Cost Estimation: Join
$$\text{SELECT}\ \text{Opeartor}\ \sigma_{R.A \ \text{\{op\}}\ \it{value}}(R)$$
Retrieve all tuples in $R$ whose values on attribute $A$ satisfy certain condition.
Factors to estimate the cost of performing a select operation.
1. No Index
	1. Unsorted data
	2. Sorted Data
2. Index
	1. Tree index (B+-tree, dense/sparse, clustered/unclustered)
	2. Hash-Based Index

Equality Joins with One Join Column
Given R

| SSN | GPA |
| --- | --- |
| 123 | 4.0 |
| 234 | 3.9 |
| 456 |     |
and S

| SSN | Addr         |
| --- | ------------ |
| 123 | ... Ames, IA |
| 888 |              |
| 234 | ...          |
then $R \bowtie S$ is

| SSN | GPA | Addr         |
| --- | --- | ------------ |
| 123 | 4.0 | ... Ames, IA |
| 234 | 3.9 | ...          |

This can be represented in (pseudo)code as
```
for each tuple r in R do {
	for each tuple s in S do {
		if r.A == s.B then add <r,s> to result
	}
}
```
1. What is the CPU cost?
2. Is $R\bowtie S$ the same as $S \bowtie R$?
## Loop Joins
### Simple Nested Loops Join
This is the the algorithm given above.
Here, we need three pages, one for R, S, and for the output.
The algorithm:
- Scan the outer relation R
- For each tuple r in R, scan the entire inner relation S
Cost:
- R has M pages with $P_{R}$ tuples per page
- S has N pages with $P_{S}$ tuples per page
- Nested loop join cost = $M+M\cdot P_R\cdot N$
### Block Nested Loops Join
Here, we have $B-2$ pages for R, one page for S, and one page for the output.
```
for each r_i of B - 2 pages of R do {
	for each s_j of s in S do {
		if r_i.a == s_j.a then add <r_i, s_j> to result
	}
}
```
This has the cost of $M+\left\lceil  \frac{M}{B-2}  \right\rceil\cdot N$ where that ceiling is the number of blocks of R for each scan of the whole S.
### Indexed Nested Loops Join
```
for each tuple r in R do {
	for each tuple r in S do {
		if r_i.a == s_j.B then add <r,s> to result
	}
}
```
Here, we use the index on the joining attribute of S.
This has the cost $M+M\cdot P_{R}\cdot(\text{cost of retrieving a matching tuple in S})$ where the cost of retrieving a matching tuple in S depends on the type of index and the number of matching tuples.
### Grace Hash-Join
The Grace Hash-Join can be split into two phases:
1. Partition Phase
	1. Partition both relations using hash function $h$
	2. R tuples in partition i will only match S tuples in partition i.
2. Join (probing) Phase
	1. Read in a partition of R, hash if using $h_{2}\ (\neq h)$
	2. Scan matching partition of S to search for matching tuples
![[gracehashjoin.png]]
Partition
- Partition $R$ into $R_{1},R_{2},\dots,R_{B-1}$ with $h$
- Partition $S$ into $S_{1},S_{2},\dots,S_{B-1}$ with $h$
Join (probing) Phase
- Partition $R_i$ into $R_{[i,1]},R_{[i,2]}\dots,R_{[i,B-2]}$ with $h2$
- Load each page in $S_i$
- For each record in the page
	- Get its hash value $v$ with $h2$
	- Match it with $R_{[i,v]}$

The cost of Grace Join, with the assumptions
- Each partition fits in the $B-2$ pages
- I/O cost for a read and a write is the same
- Ignore the cost of writing the join results
Disk I/O Cost
- Partitioning Phase:
	- I/O Cost: $2\cdot M+2\cdot N$
- Probing Phase
	- I/O Cost: $M+N$
- Total Cost = $3\cdot(M+N)$
## More on Hash Joins
Ideally, each partition fits in memory
- To increase this chance, we need to minimize partition size, which means to maximize the number of partitions
Questions
- What limits the number of partitions?
- What is the minimum memory requirement?
	- Partition Phase
	- Probing Phase

Partition Phase
- To partition $R$ into $K$ partitions, we need at least $K$ output buffer and one input buffer
- Given $B$ buffer pages, the maximum number of partitions is $B-1$
- Assume a uniform distribution, the size of each $R$ partition is equal to $\frac{M}{B-1}$
Probing Phase
- Number of pages for the in-memory hash table built during the probing phase is equal to $f\cdot \frac{M}{B-1}$
	- $f$: fudge factor that captures the increase in the hash table size from the buffer size
- Total number of pages
$$B> \frac{f\cdot M}{B-1}+2\longrightarrow B>\sqrt{ f\cdot M }$$
	- Since one page for input buffer for $S$ and another page for output buffer

If memory is not enough to store a smaller partition
- Divide a partition of $R$ into sub-partitions using another hash function $h3$
- Divide a partition of $S$ into sub-partitions using another hash function $h3$
- Sub-partition $j$ of partition $i$ in $R$ only matches sub-partition $j$ of partition $i$ in $S$
## Exercises Part 1
Consider two relations
- Sailors: 1,000 pages, 100 records/page
- Reserves: 500 pages, 80 records/page

Estimate the cost of joining the two relations with Sailors being the outer relation
- Simple nested loop join
- Block nested loop join (assuming total memory is 102 blocks)
- Index nested loop join (assuming the inner relation is indexed by a sparse and nonclustered B+-tree and the cost of searching a record takes 4 pages)
- Grace hash join (assuming total memory is 102 blocks)
Then do the same as above but with Reserves being the outer relation
## Sort-Merge Join
$$R\underset{i=j}{\bowtie}S$$
Sort $R$ and $S$ on the join attribute, then scam them to do a "merge" (on join column) and output result tuples
- Advance scan of $R$ until current tuple $R_{i}\geq \text{current tuple }S_{j}$ then advance scan of $S$ until $S_{j}\geq \text{current }R_{i}$; do this until $\text{current }R_{i}=\text{current }S_{j}$
- At this point, all $R$ tuples with same value in $R_{i}$ (current $R$ partition) and all $S$ tuples with the same value in $S_{j}$ (current $S$ partition) __match__
	- Output $<r,s>$ for all pairs of such tuples

This is an attractive choice if one relation is already sorted on the join attribute or has a clustered index on the join attribute.

Sailors

| sid | sname  | rating | age  |
| --- | ------ | ------ | ---- |
| 22  | dustin | 7      | 45.0 |
| 28  | yuppy  | 9      | 35.0 |
| 31  | lubber | 8      | 55.5 |
| 36  | lubber | 5      | 35.0 |
| 58  | rusty  | 10     | 35.5 |
Reserves

| sid | bid | day      | rname  |
| --- | --- | -------- | ------ |
| 28  | 103 | 12/4/96  | gruppy |
| 28  | 103 | 11/3/96  | yuppy  |
| 31  | 101 | 10/10/96 | dustin |
| 31  | 102 | 10/12/96 | lubber |
| 31  | 101 | 10/11/96 | lubber |
| 58  | 103 | 11/12/96 | dustin |

I/O Cost for Sort-Merge Join
- Cost of sorting: TBD $O(|R|\log|R|)+O(|S|\log|S|)$ ??
- Cost of merging: $M+N$
	- Could be up to $O(M+N)$ if the inner relation has to be scanned multiple times (very unlikely)
## Two-Phase Multi-Way Merge-Sort
If we have more than 3 buffer pages, how can we utilizer them?
Phase 1:
1. Fill all available main memory with blocks from the original relation to be sorted
2. Sort the records in main memory using main memory sorting techniques
3. Write the sorted records from main memory onto new blocks of secondary memory, forming one sorted sublist. There may be any number of these sorted sublists, which we merge in the next page
![[tpmwmsphase1.png]]
Phase 2:
1. Merge all the sorted sublists into a single sorted list
	1. Partition $MM$ into $n$ block
	2. Load $F_{i}$ to block $i$
2. Find the smallest key among the first remaining elements of all the lists (This comparison is done in main memory and a linear search is sufficient, but better techniques can be used)
3. Move the smallest element to the first available position of the output block
	1. If the output block is full, write it to disk and reinitialize the same buffer in main memory to hold the next output buffer
4. If the block from which the input smallest element was taken is now exhausted, read the next block from the same sorted sublist into the same buffer
5. If no block remains, leave its buffer empty and do not consider elements from that list
![[tpmwmsphase2.png]]

Memory requirements for Multi-Way Merge-Sort
Partition Phase:
- Given $M$ pages of main memory and a file of $|f|$ pages of data, we can partition the file into $\frac{|f|}{M}$ small files
Merge Phase:
- At least $M-1$ pages of main memory are needed to merge $\frac{|f|}{M}$ sorted lists, so we have $M-1\geq \frac{|f|}{M}$, i.e. $M(M-1)\geq|f|$
## Exercises Part 2
Do the same exercise as part one but using sort-merge join (assuming two-way sort-merge approach).

