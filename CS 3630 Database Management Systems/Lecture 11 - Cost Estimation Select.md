---
tags:
  - Notes
  - CS3630
---
# Cost Estimation: Select
`SELECT` Operator $\sigma_{\text{R.A}\ \mathbf{\{op \}}\ \text{value}}(R)$ where $\{ op\}$ just indicates the operator condition.
- Retrieve all tuples in $R$ whose values on attribute $A$ satisfy certain condition
	- $=,<,>,<>,\text{!=}$
- Factors to estimate the cost of performing a select operation
	- No index
		- unsorted data
		- sorted data
	- Index
		- tree index
		- hash-based index

`Sailors(_sid_, sname, rating, age)`
- Each `Sailors` tuple is  50 bytes (fixed length)
- Total number of tuples: 40,000
- A page size of 4K bytes
- All pages are full, _unpacked bitmap_; 96 bytes are reserved for slot directory
- How many pages for `Sailors`?
![[pageformatunpacked.png]]
- One page can contain at most $(4096-96)/50=80$ tuples
- `Sailors` occupies pages $\frac{40,000}{80}=500$
## No Index, Unsorted Data
$$\sigma_{R.A=\text{value}}(R)$$
Suppose $R$ is `Sailors`
Best access path: File scan
I/O cost: 500 pages
I/O time cost: 500 x time to access each page
Complexity: $O(|R|)$
## No Index, Unsorted Sorted File on R.A
$$\sigma_{R.A=\text{value}}(R)$$
Suppose $R$ is `Sailors`
Sorted on R.A
Best access path:
	Binary search to locate the first tuple with R.A=value
	Scan the remaining records
I/O time cost:
	$\log_{2}(|R|)+\text{cost of scan for remaining tuples}$ ($O\sim|R|$)
## Tree Index on R.A
$$\sigma_{R.A=\text{value}}(R)$$
Selection cost = 
	cost of traversing from the root to the leaf +
	cost of retrieving the pages in the sequence set +
	cost of retrieving pages containing the data records
Need to know
- Clustered or unclustered
- Dense or sparse
![[treeindexonra.png]]
## B+-Tree
- Paged and balanced-tree: each node takes a whole page and the depth from root to leaf is the same.
- B+-tree is featured being short (usually 3 or 4 layers) and fat (with a large number of fanouts)
![[examplebtree.png]]

With a B+-Tree, you can do an __Equality Search__:
1. Start from the root, find the pointer whose left key and right key values contains the search key value
2. Follow the pointer to the linked node, repeat until reaching a data node
3. Search the records in the data node and return those that match

__Range Search__ also has a similar procedure.
1. __Primary index__ on names (can be sorted)
2. __Secondary index__ on ID (cannot be sorted, otherwise would have duplicated the records)
![[btreeprimarysecondary.png]]

A B+-tree can be __dense/sparse__ and __clustered/unclustered__.

__Dense__: at least one data entry per data record
__Sparse__: at least one data entry per block/page
Pros and Cons:
- Dense: less space-efficient, but great for both equality and range search
- Sparse: more space-efficient, but need sequential search within a page
![[btreedensesparse.png]]

__Clustered Index__:
- The ordering of data records is organized the same as or close to the ordering of data entries in the index
	- A sparse index is always clustered, e.g. alternative 1 can be regarded as sparse (why?)
	- A clustered index does not have to be sparse
Pros and Cons:
- Clustered: high maintenance cost, but great for range search
- Unclustered: low maintenance cost, but high retrieval cost
	- Retrieving one record may need to load one page
![[btreeclusteredunclustered.png]]
## B+-tree Index on R.A.
$$\sigma_{R.A=\text{value}}(R)$$
- Dense, unclustered
- Size of data entry = 20 bytes
- Page size = 4K bytes; 96 bytes are reserved
- Total number of records = 100,000; record size = 40 bytes
- Reduction factor = 0.1
	- $\frac{\text{\# matching entries}}{\text{\# total entries}}$
Total cost =
	cost of traversing from root to leaf (assume max 4 I/Os) +
	cost of retrieving the pages in the sequence set +
	the cost of retrieving pages containing the data records

For dense and unclustered:
I/O cost of retrieving pages of qualifying data entries
- Matching data entries: $0.1\cdot 100,000=10,000$ entries
- Number data entries per page: $\left\lfloor  \frac{4096-96}{20}\right\rfloor = 200$
- Pages of matching data entries = $\frac{10,000}{200}=50$ pages
I/O cost of retrieving qualifying tuples
- 10,000 pages since the index is unclustered, the qualifying tuples are not always in the same order as the data entries
- In the worse case, for each qualifying data entry, one I/O is needed
Total I/O cost = $4+50+10,000$ pages
![[btreedenseunclustered.png]]

For dense and clustered:
I/O cost of retrieving pages of qualifying data entries
- Matching data entries: $0.1\cdot 100,000=10,000$ entries
- Number data entries per page: $\left\lfloor  \frac{4096-96}{20}\right\rfloor = 200$
- Number pages of matching data entries = $\frac{10,000}{200}=50$ pages
I/O cost of retrieving qualifying tuples
- Number of matching tuples = 10,000
- Since the index is dense and clustered, the qualifying tuples are also clustered
- Number of pages = $\frac{10,000}{100}=100$ due to $\frac{4096-96}{40}=100$ tuples per page
Total I/O cost = $4+50+100$ pages
![[btreedenseclustered.png]]

For sparse and clustered (has to be clustered)
I/O cost of retrieving pages of qualifying data entries
- Number matching data entries: $0.1\cdot 100,000=10,000$ entries
- Number data entries per page: $\left\lfloor  \frac{4096-96}{20}\right\rfloor = 200$
- Pages of matching data entries = $\left\lceil  \frac{100}{200}  \right\rceil=1$ page
I/O cost of retrieving qualifying tuples
- Number of matching tuples = 10,000
- Since the index is clustered, the qualifying tuples are also clustered
- Number of pages = $\left\lceil  \frac{10,000}{100}  \right\rceil$ due to 100 tuples per page
Total I/O cost = $4+1+100$ pages
![[btreesparseclustered.png]]
## Hashed-Based Index
Use a hashed file (clustered based on hash value)
- File is a collection of __buckets__
- Bucket = __primary page__ plus zero or more __overflow pages__
- __Hashing function h__: $h(r) =$ bucket in which record $r$ belongs. __h__ looks at only some of the fields of $r$, called the __search fields__.
![[hashedfileclustered.png]]
Cost = the number of pages in bucket with the corresponding hash value.
The efficiency depends on
- Hash function
- Data skew factor

The __Hash-Based Index__
$$\sigma_{R.A=\text{value}}(R)$$
The records have been sorted according to names.
![[hashedbasedindex.png]]
I/O cost = cost for retrieving the matching data entries + cost for retrieving the qualifying tuples
- Total Number of records: 100,000
- Reduction factor: 0.01 (the rate of the records that satisfy the query condition over the total number of records)
- Cost for searching the matching data entry: 1.2 I/O
- Each page holds 1,000 data entries
I/O cost of retrieving pages of matching data entries
	- Matching data entries: $0.01\cdot 100,000=1,000$
	- Number of pages of matching data entries $\frac{0.01\cdot 100,000}{1,000}=1$ pages
	- I/O cost = $10\cdot 1.2$, estimated as 2 pages
I/O cost for retrieving the qualifying tuples = $1,000$ pages (or the maximum pages)
Total cost = $2+1,000=1,002$ pages
## Overview
The factors to consider for
$$\sigma_{R.A\ \mathbf{\{op\}}\ \text{value}}(R)$$
- No index
	- Unsorted data
	- Sorted data
- Index
	- Tree Index
		- Dense/Sparse
		- Clustered/Unclustered
	- Hash-Based Index