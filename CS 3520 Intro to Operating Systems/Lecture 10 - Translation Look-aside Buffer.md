---
tags:
  - Notes
  - CS3520
---
# Translation Look-Aside Buffer (TLB) (Chapter 19)
The main limitation of [[Lecture 09 - Paging|paging]] is that it's stored in the main memory, which means every memory access requires an additional read to look up the page table entry. This is an unacceptable overhead.

What if we store a cache of "popular" page table entries near the MMU hardware. This is called the __translation look-aside buffer (TLB)__. It's a cache which can be accessed in a _single_ CPU cycle.

On each memory access
- Look for VPN in TLB cache
- If found (TLB hit) return entry
- Else (TLB miss) get entry from page table in main memory
- Store entry to cache (possibly replacing some other entry)
![[tlbexample.png]]
![[tlbexamplemiss.png]]

The basic fields of an entry are the VPN, PFN, and a bit that indicates whether entry is valid.
Note: valid bit in cache is NOT the same as the valid bit in the page table; it indicates if the cache entry is valid

| VPN | PFN | Valid |
| --- | --- | ----- |
| 10  | 100 | 1     |
| -   | -   | 0     |
| 11  | 170 | 1     |
| -   | -   | 0     |

Why does this work? If all memory accesses were random, then a cache would be useless. However, by observation of real programs, we can see patterns
- _Spatial locality_ - address of memory access is likely to be close the previous access
	- Sequential memory is common
		- Example 1: Program instructions are read sequentially from memory
		- Example 2: A common task such as iterating through an array
- _Temporal locality_ - addresses likely to repeat in time
	- Programs loop... like a lot

Performance wise, recall that a memory access is 100s of times slower than a cache lookup. Therefore, we really want to avoid cache misses. Thus, it's important to consider
- *What is in hardware and what is in software?*
	The TLB cache lookup must be in hardware. To handle a TLB miss
	- Some systems answer hardware
	- Other systems, a TLB miss results in a trap and the OS takes over
	If a system is working well, misses should be very rare and its ok for rare events to be slow. The priority is making common events fast.
- *How to decide what to keep in cache?*
	To add a new TLB cache entry when the cache is full, we need to replace an old one. How do we decide which to replace?
	- __Least-recently-used (LRU)__ - replace the entry that was used the longest ago
	- __Random__ - replace an entry at random
	More replacement policies will be covered in detail when we cover [[Lecture 11 - Swap Mechanism|swap]]
- *What happens when there is a context switch?*
	Each process has its own page table. So what happens to the TLB cache on context switch?
	- Simple solution is to flush the cache
	- An alternative is to add __address space identifier (ASID)__ to track which page table an entry is from
	ASID has the advantage that we might return to a previous process before all entries are replaced

| VPN | PFN | valid | prot | ASID |
| --- | --- | ----- | ---- | ---- |
| 10  | 100 | 1     | rwx  | 1    |
| -   | -   | 0     | -    | -    |
| 10  | 170 | 1     | rwx  | 2    |
| -   | -   | 0     | -    | -    |
	Context switches greatly increase the chance of misses, which is another reason to avoid frequent context switches.