---
tags:
  - Notes
  - CS3520
---
# Swap Mechanism (Chapter 21)
Users have the expectation that they can run many programs concurrently. The memory requirements of all processes combined can easily exceed the total physical memory. But there's a key observation
- At any time, many processes are idle
- Only a few pages account for most memory accesses
Thus, we could store rarely used pages on disk.

This is known as the __swap space__. When physical memory is full, less used pages are moved to the swap space, which is divided into __blocks__ that can hold one page.
![[swapspace.png]]

For example, in pyrite
```bash
pyrite-n4:>swapon -s
 Filename     Type       Size     Used     Priority
/dev/dm-1   partition   4194300    0         -2
/dev/zram0  partition   8112124   68352      100

pyrite-n4:>top
Tasks: 289 total, 1 running, 288 sleeping, 0 stopped, 0 zombie
%Cpu(s): 0.0us, 0.2sy, 0.1ni, 99.4id, 0.0wa, 0.1hi, 0.1si, 0.0st
MiB Mem:  7922.5 total,  1773.9 free,  1329.4 used, 4819.1 buff/cache
MiB Swap: 12018.0 total, 11951.2 free, 66.8 used,   6293.8 avail Mem
```

The page table has a __present bit__ to indicate if a page is in physical memory (1) or in swap (0)
![[presentbit.png]]

What do we do when a page is not present? When program tries to access memory that is on a page currently in swap, a __page fault__ occurs. The page fault is just a trap dealt with by OS code called the __page-fault handler__. This handler needs to move the page back to main memory. It may require making room by _swapping_ some other page into swap space.

On each memory access
- MMU finds page table entry (in TLB cache or in page table)
- If present=1 then use frame number to complete memory access
- Else (page fault) cause trap
- OS handles trap in page-fault handler
- OS swaps page into main memory
- OS returns from trap and MMU completes memory access
![[pagefaulthandler.png]]

Why not just put everything on disk? Main memory is 100x slower than the CPU. SSD drive is 100x (or more) slower than main memory. 
The swap enables large easy to use address spaces, but the cost of page fault is enormous, so we really want to avoid them.

Once again, there are some important considerations
- _How to decide which page to replace?_
	We need to decide on the page to evict (__page out__) so a page can be brought back to memory (__page in__).
	There are many __page-replacement policies__, just like we saw with TLB
	- First In First Out (FIFO)
	- Least Recently Used (LRU)
	- Random
	- and much more
- _What happens to performance when memory is full?_
	Assume the main memory is full. What happens when a user starts a new application? We get several page faults!!!
	The OS proactively moves pages to swap to always keep a small amount of memory free for responding to sudden activity. To do this, it has two thresholds __high watermark__ and __low watermark__
	- When free memory drops below low watermark, OS starts background task to start pushing pages to swap space which stops when free memory passes the high watermark.

## Exampels in xv6-riscv 
```c
// Riscv.h

#define PGSIZE 4096  // bytes per page
#define PGSHIFT 12   // bits of offset within a page

// get the VA of the starting of the page containing VA a
#define PGROUNDDOWN(a) (((a)) & ~(PGSIZE-1)) 

// get the VA of the starting of the next page of the page containing VA a
#define PGROUNDUP(sz) (((sz)+PGSIZE-1) & ~(PGSIZE-1))
```
### Get Arguments of System Call
```c
// syscall.c

// Retrieve an argument as a pointer.
// Doesn't check for legality since copyin/copyout will do that.
void argaddr(int n, uint64 *ip) {
	*ip = argaw(n);
}
// note: the obtain address is VA (virtual address)

// get the n-th arg of current process' systemcall
static uint64 argaw(int n) {
	struct proc *p = myproc();
	switch (n) {
		case 0:
			return p->trapframe->a0;
		case 1:
			return p->trapframe->a1;
		case 2:
			return p->trapframe->a2;
		case 3:
			return p->trapframe->a3;
		case 4:
			return p->trapframe->a4;
		case 5:
			return p->trapframe->a5;
	}
	return -1;
}
```
### Copy from Kernel to User Space
```c
// vm.c

int copyout(pagetable_t pagetable, uint64 dstva, char* src, uint64 len) {
	uint64 n, va0, pa0;
	while (len > 0) {
		va0 = PGROUNDDOWN(dstva);
		
		// find PA of VA va0
		pa0 = walkaddr(pagetable, va0);
		if (pa0 == 0) {
			return -1; 
		}
		
		n = PGSIZE - (dstva - va0);
		if (n > len) {
			n = len;
		}

		memmove((void*)(pa0 + (dstva - va0)), src, n); // move within 1 page at one time
		len -= n;
		src += n;
		dstva = va0 + PGSIZE;
	}
	return 0;
}
```
### Address Translation
```c
// vm.c

// Return the address of the PTE in page table that corresponds 
// to virtual address va.
// If alloc != 0, create any required page-table pages.
pte_t * walk(pagetable_t pagetable, uint64 va, ...) {
	if (va >= MAXVA) { panic("walk"); }

	// risc-v has three levels of page-table pages
	// A page-table page contains 512 64-bit PTEs.
	// A 64-bit virtual address is split into five fields
	// 39..63 - must be zero
	// 30..38 - 9 bits of level-2 index
	// 21..29 -- 9 bits of level-1 index
	// 12..20 - 9 bits of level-0 index
	//0..11 - 12 bits of bye offset within the page
	for (int level = 2; level > 0; level--) {
		pte_t* pte = &pagetable[PX(level, va)];
		if(*pte & PTE_V) {
			pagetable = (pagetable_t)PTE2PA(*pte);
		} else {
			...
		}
	}
	return &pagetable[PX(0, va)];
}

uint64 walkaddr(pagetable_t pagetable, uint64 va) {
	/*
	 * Look up a virtual address, and return the physical address
	 * or 0 if not mapped.
	 * Can only be used to look up user pages.
	 * va must be the VA of the starting of a page.
	 */
	pte_t* pte;
	uint64 pa;
	if (va >= MAXVA) { return 0; }

	pte = walk(pagetable, va, 0);
	if (pte == 0) { return 0; }
	if ((*pte & PTE_V) == 0) { return 0; }  // valid?
	if ((*pte & PTE_U) == 0) { return 0; }  // user allowed to access?
	pa = PTE2PA(*pte);
	return pa;
}
```