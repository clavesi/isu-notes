---
tags:
  - Notes
  - CS3630
---
# External Sorting
We have an in-memory sort: _Quick Sort_ where
1. Pick one element in the array which will be the pivot
2. Make one pass through the array—a partition step—rearranging the entries by
	1. Starting from left, find the item that is larger than the pivot
	2. Starting from right find the item that is smaller than the pivot
	3. Switch left and right
3. Recursively apply quick sort to the part of the array that is to the left of the pivot and to the part on its right.

$O(n\log n)$ on average and worst case $O(n^2)$

Of course, sometimes this can be done in RAM. But why not just use virtual memory? This way requires a 2-way sort and 3 buffers
![[virtualmemorysort.png]]
This two-way external merge sort
- Each pass, we read and write each page in file
- $N$ pages in the file means the number of passes is $\lceil \log_{2} N \rceil + 1$
- So the total cost is $2N(\lceil \log_{2}N \rceil+1)$
![[externalmergesort.png]]

Can we do this better?
![[virtualmemorysortbetter.png]]
We have three buffers, let's use them fully.
![[externalmergesortbetter.png]]

If we have more than 3 buffer pages, how can we utilize them? This is a two-phase multi-way merge-sort
Phase 1:
1. Fill all available main memory with blocks from the original relation to be sorted
2. Sort the records in main memory using main memory sorting techniques
3. Write the sorted records from main memory onto new blocks of secondary memory, forming one sorted list. (There may be any number of these sorted lists, which we will merge in the next phase)
![[tpmwmsphase1.png]]
Phase 2:
1. Merge all the sorted lists into a single sorted list
	1. Let $m$ be the pages of main memory
	2. Reserve 1 page for output
	3. Merge $m-1$ lists, and so on so forth
		- Find the smallest key among the first remaining elements of all the lists (This comparison is done in main memory and a linear search is sufficient. Better techniques can be used.)
		- Move the smallest element to the first available position of the output buffer.
			- If the output block is full, write it to disk and reinitialize the same buffer in main memory to hold the next output block
		- If the buffer from which the input smallest element was taken is now exhausted, read the next page from the same sorted list into the same buffer
		- If a list does not have any page to load, leave its buffer empty and do not consider elements from that list
![[tpmwmsphase2.png]]

The performance of this multi-way merge-sort
In the partition phase:
- Given $M$ pages of main memory and a file of $|f|$ pages, we can partition the file into $\frac{|F|}{M}$ small files.
Merge phase:
- For each phase, merge the first $M-1$ lists into one list, the next $M-1$ lists into one list, and so on so forth
- Repeat the process of merge until only list is left
- If we have the memory $M-1 \geq \frac{|f|}{M}$ i.e. $M(M-1)\geq|f|$, we can merge all $\frac{|f|}{M}$ sorted lists in a single phase
![[mwmsperformanceanalysismergephase.png]]
