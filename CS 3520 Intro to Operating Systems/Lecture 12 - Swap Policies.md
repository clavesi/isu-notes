---
tags:
  - Notes
  - CS3520
---
# Swap Policies (Chapter 22)
We've already seen the issue of _replacement policy_ in two contexts: [[Lecture 10 - Translation Look-aside Buffer|TLB cache]] and [[Lecture 11 - Swap Mechanism|swap]]. Indeed, it's a common and challenging problem. Miss rates need to be low since every miss is costly, but the policy must be efficient. _So, how do we decide which page to evict?_

Main memory can only hold a subset of all pages in the system, the rest are pushed to the disk (swap space). In a sense, main memory is a "cache" of the systems "popular pages". We will discuss replacement polices from the perspective of a cache, but keep in mind the following interpretation for swap
- cache "hit" = page is in main memory
- cache "miss" = page fault (page is in swap space)

We will examine the performance of policies for specific memory access patterns called __page reference strings__. Suppose the memory accesses on a system look like the following

| Page Offset | 112 | 58  | 114 | 200 | 220 | 200 | 290 | 58  | 224 |
| ----------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Page Number | 0   | 0   | 0   | 1   | 1   | 1   | 2   | 0   | 1   |
Every time there is a page fault, the page must be brought to main memory. Consecutive repeated page accesses can never cause additional misses, for this reason they are not interested in when evaluating policy performance and so we remove them from the reference string.
Example Reference String (with consecutive repeated pages removed): 0, 1, 2, 0, 1

To evaluate policies, we need a point of comparison. What are the fewest possible misses for a given cache size?
__Optimal (OPT)__ — assume we can predict the future and always choose to evict the page that will be used furthest out (or any page that will never be used again)

| Page     | 0   | 1   | 2   | 0   | 1   | 3   | 0   | 3   | 1   | 2   | 1   |
| -------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hit/Miss | M   | M   | M   | H   | H   | M   | H   | H   | H   | M   | H   |
| Evict    |     |     |     |     |     | 2   |     |     |     | 3   |     |
| Cache[0] | -   | -   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   |
| Cache[1] | -   | 0   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   |
| Cache[2] | 0   | 1   | 2   | 2   | 2   | 3   | 3   | 3   | 3   | 2   | 2   |
For reference string 0,1,2,0,1,3,0,3,1,2,1 and a cache size of 3, no policy will ever have fewer than 5 misses.
## FIFO
__FIFO__—evict the page that has been in memory the longest.
Advantage:
- Easy to implement and fast ($O(1)$ operations)
- Can be implemented in a fixed size cache using a circular buffer

| Page       | 0   | 1   | 2   | 0   | 1   | 3   | 0   | 3   | 1   | 2   | 1   |
| ---------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hit/Miss   | M   | M   | M   | H   | H   | M   | M   | H   | M   | M   | H   |
| Evict      |     |     |     |     |     | 0   | 1   |     | 2   | 3   |     |
| Queue Head | -   | -   | 0   | 0   | 0   | 1   | 2   | 2   | 3   | 0   | 0   |
|            | -   | 0   | 1   | 1   | 1   | 2   | 3   | 3   | 0   | 1   | 1   |
| Queue Tail | 0   | 1   | 2   | 2   | 2   | 3   | 0   | 0   | 1   | 2   | 2   |

Intuitively, we would expect a larger cache to perform better, or at least as well, as a smaller cache. However, FIFO has a strange edge case known as __Bélády's Anomaly__, where sometimes a larger cache does _worse_.

For a cache size 3 (9 misses)

| Page       | 1   | 2   | 3   | 4   | 1   | 2   | 5   | 1   | 2   | 3   | 4   | 5   |
| ---------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hit/Miss   | M   | M   | M   | M   | M   | M   | M   | H   | H   | M   | M   | H   |
| Evict      |     |     |     | 1   | 2   | 3   | 4   |     |     | 1   | 2   |     |
| Queue Head | -   | -   | 1   | 2   | 3   | 4   | 1   | 1   | 1   | 2   | 5   | 5   |
|            | -   | 1   | 2   | 3   | 4   | 1   | 2   | 2   | 2   | 5   | 3   | 3   |
| Queue Tail | 1   | 2   | 3   | 4   | 1   | 2   | 5   | 5   | 5   | 3   | 4   | 4   |
and for a cache size 4 (10 misses)

| Page       | 1   | 2   | 3   | 4   | 1   | 2   | 5   | 1   | 2   | 3   | 4   | 5   |
| ---------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hit/Miss   | M   | M   | M   | M   | H   | H   | M   | M   | M   | M   | M   | M   |
| Evict      |     |     |     |     |     |     | 1   | 2   | 3   | 4   | 5   | 1   |
| Queue Head | -   | -   | -   | 1   | 1   | 1   | 2   | 3   | 4   | 5   | 1   | 2   |
|            | -   | -   | 1   | 2   | 2   | 2   | 3   | 4   | 5   | 1   | 2   | 3   |
|            | -   | 1   | 2   | 3   | 3   | 3   | 4   | 5   | 1   | 2   | 3   | 4   |
| Queue Tail | 1   | 2   | 3   | 4   | 4   | 4   | 5   | 1   | 2   | 3   | 4   | 5   |
## Random
__Random__—evict a page at random.
Advantages
- Easy to implement and fast:
- No corner cases such as Bélády's anomaly is possible because the algorithm is not influenced by order of pages

| Page     | 0   | 1   | 2   | 0   | 1   | 3   | 0   | 3   | 1   | 2   | 1   |
| -------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hit/Miss | M   | M   | M   | H   | H   | M   | M   | H   | M   | H   | H   |
| Evict    |     |     |     |     |     | 0   | 1   |     | 3   |     |     |
| Cache[0] | -   | -   | 0   | 0   | 0   | 1   | 2   | 2   | 2   | 2   | 2   |
| Cache[1] | -   | 1   | 1   | 1   | 1   | 2   | 3   | 3   | 0   | 0   | 0   |
| Cache[2] | 0   | 0   | 2   | 2   | 2   | 3   | 0   | 0   | 1   | 1   | 1   |
## LRU
__LRU__—evict the page used the least recently
Advantages:
- Better performance than FIFO
- No Bélády's anomaly possible
Disadvantages:
- Slow accounting to do on every page access

| Page         | 0   | 1   | 2   | 0   | 1   | 3   | 0   | 3   | 1   | 2   | 1   |
| ------------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hit/Miss     | M   | M   | M   | H   | H   | M   | H   | H   | H   | M   | H   |
| Evict        |     |     |     |     |     | 2   |     |     |     | 0   |     |
| Least Recent | -   | -   | 0   | 1   | 2   | 0   | 1   | 1   | 0   | 2   | 3   |
|              | -   | 0   | 1   | 2   | 0   | 1   | 3   | 0   | 3   | 3   | 2   |
| Most Recent  | 0   | 1   | 2   | 0   | 1   | 3   | 0   | 3   | 1   | 1   | 1   |
## Clock Algorithm
LRU performs the closest in optimal for typical workloads, but it's really costly on every memory access. The __Clock Algorithm__ is a way to approximate LRU cheaply.

Add extra _use bit_ to page table entry and on every memory access MMU sets use bit of page to 1. When looking for page to evict:
- Visit pages in round-robin order
- If page use bit is 0, choose that page to evict
- Else, set use bit to 0 and continue search

_Example_: Frames after accessing: 0 1 2 0 1

| Frame # | 0   | 1   | 2   |
| ------- | --- | --- | --- |
| Page    | 0   | 1   | 2   |
| Use Bit | 1   | 1   | 1   |
No eviction, all pages are marked as used recently.
To access page: 3

| Frame # | 0         | 1      | 2      |
| ------- | --------- | ------ | ------ |
| Page    | 0->_3_    | 1      | 2      |
| Use Bit | 1->_0->1_ | 1->_0_ | 1->_0_ |
Page 0 (not exactly the LRU) is evicted; then page 3 (new) is marked as used recently.
To access pages: 1 3

| Frame # | 0   | 1      | 2   |
| ------- | --- | ------ | --- |
| Page    | 3   | 1      | 2   |
| Use Bit | 1   | 0->_1_ | 0   |
No eviction; pages 1 and 3 are marked as recently used
To access pages: 0

| Frame # | 0   | 1      | 2      |
| ------- | --- | ------ | ------ |
| Page    | 3   | 1      | 2->_0_ |
| Use Bit | 1   | 1->_0_ | 0->_1_ |
Page 2 (the LRU) is evicted; page 0 (new) is marked as used recently
## Dirty Bit Optimization
If a page has only been read from (never written to) there is no reason to write it back to the swap space (if the swap page is large enough to contain a copy of it already) when it's evicted.

Add a __dirty bit__ to the page table, initialize it to 0, and on every write to the page table, the MMU sets the bit to 1.

Can also make the clock algorithm more efficient. First, try to find a page with dirty bit and use bit both set to 0, because it's a lower cost to replace.
## Workload
Without locality (all access random), none of these policies (except the cheating OPT) provide cost-effective benefit. If main memory is 50% of total pages, there would only be a 50% hit rate.
![[nolocalityworkload.png]]


More typical is the __80-20 workload__ (80% of accesses are to 20% of pages). A few pages get most accesses and most pages get few accesses. This is a result from locality (either spatial or temporal). LRU performs closest to optimal, FIFO and RAND perform the same.
![[8020workload.png]]


The __looping-sequential workload__ assumes a loop that repeatedly reads page 0 to 49 in increasing order. When cache size is below 50, LRU and FIFO have same corner case that causes every access to be a miss. Random avoids these corner cases.
![[loopingsequentialworkload.png]]

The clock policy with the 80-20 workload is a _very close approximation_ of LRU.
![[clockwith8020workload.png]]
## Thrashing
_Example_: System  has two processes that both sequentially read from $N$ pages in a continuous loop. The system only has enough main memory to store $N$ pages.
Thrashing is when the process is spending more time on handling page-fault than executing
- Starts at one process and snowballs into several processes thrashing
- Multiprogramming and multitasking make it worse, not better
- Sudden and extreme drop in system performance
Need to reduce the amount of multiprogramming and multitasking to avoid thrashing.
## Examples in xv6-riscv
`Riscv.h`
```c
#define PGSIZE 4096 // bytes per page
#define PGSHIFT 12  // bits of offset within a page

// get the VA of the starting of the page containing VA a
#define PGROUNDDOWN(a) (((a)) & ~(PGSIZE - 1))

// get the VA of the starting of the next page of the page containing VA a
#define PGROUNDUP(sz) (((sz) + PGSIZE - 1) & ~(PGSIZE - 1))
```

Copy from kernel to user space (`vm.c`)
```c
int copyout(pagetable_t pagetable, uint64 dstva, char* src, uint64 len) {
	uint64 n, va0, pa0;
	while (len > 0) {
		va0 = PGROUNDDOWN(dstva);
		// find PA of VA va0
		pa0 = walkaddr(pagetable va0);
		if (pa0 == 0) { return -1; }
		
		n = PGSIZE - (dstva - va0);
		if (n > len) {
			n = len;
		}
		memmove((void*)(pa0 + (dstva - va0)), src, n);
		len -= n;
		src += n;
		dstva = va0 + PGSIZE;
	}
	return 0;
}
```
Address translation (`vm.c`)
```c
pte_t* walk(pagetable_t pagetable, uint64 va, ...) {
	if (va >= MAXVA) {
		panic("walk");
		for (int level = 2; level > 0; level--) {
			pte_t* pte = &pagetable[PX(level, va)];
			if(*pte & PTER_V) {
				pagetable = (pagetable_t)PTE2PA(*pte);
			} else {
			...
			}
		}
	}
	rturn &pagetable[PX(0, va)];
}

uint64 walkadadr(pagetable_t pagetable, uint64 va) {
	pte_t* pte;
	uint64 pa;
	if (va >= MAXVA) { return 0; }
	pte = walk(pagetable, va, 0);
	if (pte == 0) { return 0; }
	if ((*pte & PTE_V) == 0) { return 0; }
	if ((*pte & PTE_U) == 0) { return 0; }
	pa = PTE2PA(*pte);
	return pa;
}
```