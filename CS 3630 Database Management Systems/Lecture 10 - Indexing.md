---
tags:
  - Notes
  - CS3630
---
# Indexing
Consider a file of `Students(name, gpa)` records stored by `gpa`
- Suppose the data file has 5 data pages
- Search for students whose `gpa = 2.2`
	- Here `gpa` is called "search key"
- With binary search, how many pages need to be accessed?
![[indexingmotivationexample.png]]

- Search for students whose `gpa > 2.6`
- With binary search, how many pages need to be accessed?
Index page, which stores a number of entries, each being in the form of `<search key value, page id>`
![[indexingmotivationexample2.png]]
Index page and data page are of the same size. Index page can hold a lot more entries than data page
- Index page only stores the values on attribute
- Data pages stores all attribute values of records

When records are sorted, indexing can be dense or sparse
- Dense indexing: every record has one index entry
![[indexingdenseindexing.png]]
- Sparse indexing: usually one page has only one entry
![[indexingsparseindexing.png]]

When records are not sorted (i.e. unclustered), indexing must be dense—every record must have an entry in the index file
![[indexingunclusteredindexing.png]]
## Index Sequential Access Method (ISAM)
![[indexingisam.png]]
### Example
![[indexingisamexample.png]]
Given a set of records, we can sort the records on an attribute, then build the ISAM tree in from bottom up.

After inserting `23*, 48*, 41*, 42*`, we get
![[indexingisamexampleafterinsert.png]]
### Comments on ISAM
- File creation: Leaf (data) pages allocated sequentially, sorted by search key; then index pages are allocated, then space for overflow pages
- Index entries: `<search key value, page id>`; they "direct" search for data entries, which are in leaf pages
- Operations
	- Search: Start at root; use key comparisons to go to leaf. Cost is proportional to $\log_{F}N$ where $F$ is the number of entries per index page and $N$ is the number of leaf pages.
	- Insert: Find leaf data entry belongs to and put it there
	- Delete: Find and remove rom leaf; if empty overflow page, de-allocate
- ISAM has a static tree structure—inserts/delete affect only leaf page
### Problems with ISAM
![[indexingisamexample.png]]
Given a set of records, we can sort the records on an attribute, then build the ISAM tree in from bottom up. After that, insertion and deletion are performed from top down.

What happens if we don't have the set of records to start with? If the records come one at a time, can the ISAM handle them well?
## B+-Tree
> [!tip]
>A nice visualization of inserting, deleting, and finding in a B+ tree can be found [here](https://www.cs.usfca.edu/~galles/visualization/BPlusTree.html)

There are two types of index node
- A directory node stores a set of index entries, each linking to another index node
	- The entries are sorted
- A data entry node or a set of data entries, each linking to a data record or a data node (or data page)
	- Chained to form a sequence
	- Stores a set of records, which may or may not be sorted
![[examplebtree.png]]

A __paged-tree__ is where each node takes a whole page
- For an index node, a page stores $n$ keys and $n+1$ pointers, where $n$ is the largest number subject to $n\cdot \text{SearchKeySize}+(n+1)\cdot \text{Pointers}\leq \text{PageSize}$
- For a data node, a page stores $m$ records where $m=\frac{\text{PageSize}}{\text{RecordSize}}$
B+-tree is featured being short (usually three or four layers) and fat (with a large number of fanouts)

In the case of a paged-tree, suppose we have a SearchKeySize = 8 bytes, PointerSize = 4 bytes, PageSize = 1 Kb, and then we have $8n+4(n+1)\leq 1024$, i.e. $n\leq 85$.
In this case, $\text{Fanout}(\text{max})=n+1=86$. That is, one node can have 86 children.
Some more questions:
- How many data pages can be indexed by a tree with a depth of 1?
	- $86+86^2=86+7396$, which is roughly 7k pages
- How about depth of 3?
	- $86+86^2+86^3+86^4$
- For a depth of 3, what is the required space for indexing?
	- About 640 Mb
- What if PageSize = 4 Kb (configured for x86-64)?
	- You can use 100 Mb to index 40 Gb data
### Equality Search
With a B+-Tree, you can do an __Equality Search__:
1. Start from the root, find the pointer whose left key and right key values contains the search key value
2. Follow the pointer to the linked node, repeat until reaching a data node
3. Search the records in the data node and return those that match

__Range Search__ also has a similar procedure.
### Insert/Delete
Inserting a record with a key value of $k$ goes like
1. Search the data entry node that contains $k$
2. Insert the record to the linked data node
	1. The insertion may cause the data node to be full, in which case the data node is split
		1. The split may propagate up, causing the root node to split, in which case a new root is created

Deleting is just a reverse Insert
### Example B+-Tree Inserts
#### Example 1
Each page can store up to 4 search keys.

How many pointers can it store? What is the page size?
Search key values: 20, 15, 80, 50, 60, 73, 75, 23, 30, 34, 78, 12, 15

1. Start with an empty node $R$
2. Insert 20, 15, 80
3. Insert 50, $R$ is now full and needs to be split
	1. Get a new empty node $N$
	2. Move half of the entries from $R$ to $N$
4. Create a new root node
	1. $P_{0}$ links to $R$ and $P_1$ links to $N$
	2. Set the first key value to the last value in $N$ (or the first value in $A$, but be consistent!)
5. Insert  60 to the new root
6. Keep inserting the rest of the values
	1. Whenever a node overflows, split it
	2. A split adds a new key value and a new point in the parent node, which may cause it to overflow and split
	3. A split may propagate up to the root node and cause it to split, in which case the depth of tree increases by one
![[btreeinsertexample1.png]]
#### Example 2
Each page can store up to 5 search keys.

How many pointers can it store? What is the page size?
Search key values: 20, 15, 80, 50, 60, 73, 75, 23, 30, 34, 78, 12, 15
![[btreeinsertexample2.png]]
### Implementation
```java
// Set the value of n based on the size of page,
// search key value, and pointer
const int n = 20;
class Node {
	type keyValues[n];
	Node pointer[n+1];
}

int insert(type value) // or a record
```

LEFT OFF AT SLIDE 21. A bunch of the remaining slides are also in Lecture 11, so you need to figure out what to include, or maybe even just move here, and what to add.