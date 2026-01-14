---
tags:
  - Notes
  - CS3520
---
# Paging (Chapter 18)
[[Lecture 08 - Segmentation|Segmentation]] made code, stack, and heap independently relocatable. However, segments can become arbitrarily large contiguous regions of memory, resulting in external fragmentation.
What if we divide the address space into equal size _pages_?

The address space gets divided into equal sized pages that can be stored in frames.
It uses a __page table__ with one page table for each process.
- __Virtual Page Number (VPN)__ is the index of the table
- __Physical Frame Number (PFN)__ points to the frame in physical memory
- __Valid bit__ indicates if the table entry is valid (not all of the address space needs to be mapped)
 ![[CS 3520 Intro to Operating Systems/img/pagetable.png]]
## Virtual Address Bits
The virtual address is divided into  VPN and offset bits
![[virtualaddressbits.png]]
```c
VPN = VirtualAddress >> NUM_OFFSET_BITS // NUM_OFFSET_BITS = 4
Offset = VirtualAddress & OFFSET_MASK // OFFSET MASK = 001111
```
If the total address space is $2^m$ bytes and page size is $2^n$ bytes, then
- VPN is $m-n$ bits
- Offset is $n$ bits

Question: If the address space is 1GB and page size is 4KB, how many bits is the VPN?
1GB = $2^{30}$, 4KB = $2^{12}$, therefore VPN is $30-12=18$ bits.
Checking, 4KB * $2^{18}$ does equal 1GB
## Physical Address Bits
![[physicaladdressbits.png]]
If the physical address space is $2^m$ bytes and frame (also page) size is $2^n$ bytes, then
- PFN is $m-n$ bits
- Offset is $n$ bits
Therefore, calculate physical address as
$$\text{PhysAddr} = \text{PFN}\cdot \text{frame\_offset}+ \text{offset}$$
or in binary arithmetic
$$
\text{PhysAddr}= (\text{PFN} << \text{NUM\_OFFSET\_BITS}) \,|\, \text{offset}$$
Keep in mind the total physical memory and address space size _may not be the same_.

Question: Assume the page size is 4KB, what is the address for frame 10 and offset 128?
4KB * 10 + 128 = 41,088
## Address Translation
The steps performed in the hardware (MMU) are
1. Compute page number— ($\text{VPN}=\text{VirtualAddress} >> \text{NUM\_OFFSET\_BITS}$)
2. Look up page in page table to find frame number
3. Confirm that access to page is allowed (e.g., valid bit set)
4. Compute physical address— ($\text{PhysAddr}=(\text{PFN} << \text{NUM\_OFFSET\_BITS})\,|\,\text{offset}$)
![[addresstranslationbits.png]]

_Example_:
![[addresstranslationbitsexample.png]]
Virt address _010_ 00000000000010 => Phys address _111_ 00000000000010
VPN: 2 => check page table => PFN: 7
Virt address _111_ 00000000000010 => Phys address 

Virt address _101_ 00000000000011 => Phys address
## Free Memory Management
The OS needs to know which frames are not in use, a simple method is a linked list. This has no external fragmentation since there are no unusable gaps between frames with pages. However, pages can have __internal fragmentation__ where a portion of the page is unused.

This leads to a tradeoff
- Small page size means bigger page table (more entries)
- Bigger page size means more internal fragmentation
The typical page size is 8KB in Linux

> [!info] Process Control Block (struct proc) in xv6
> In our process control block
> ```c
>struct proc {
>	// ...
>	pagetable_t pagetable;       // User page table
>	// ...
>};
>```

There is a concern here. Each process has its own page table which the OS stores in frames in physical memory. Linux's page size is 8KB and on pyrite, we saw the address space is 140TB, which is about 17 million page table entries for every single process. Linux reduces this size with multi-level (3-level tree structure) page tables.

Page table lookup is slow, every memory access requires additional memory access(es). How do we speed up memory?