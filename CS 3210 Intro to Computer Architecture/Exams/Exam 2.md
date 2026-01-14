---
tags:
  - CS321
  - Exam
---
# Exam 2
1) _Divide 14 by 3 as 4-bit, unsigned, binary integers. Use the algorithm given in section 3.4, and show your steps in a table like figure 3.10. In the interest of brevity, you may omit the lines for steps one and two, and write only the step three lines (the values at the end of each iteration)._


2) _Give your answers below as strings of 32 zeros and ones_
	a) _Convert 17 to 32-bit IEEE 754_
	b) _Convert -1.875 to 32-bit IEEE 754_

3) _Calculate $5.5 \times 2.25 (=12.375)$ using the algorithm for floating point multiplication given in section 3.5. You must show work for credit!_
	_5.5 == 01000000101100000000000000000000_
	_2.25  == 01000000000100000000000000000000_
	_12.375 == 01000001010001100000000000000000_
	
4) _On an unpipelined processor, instruction throughput is exactly one per cycle. A pipelined processor has amortized throughput of one instruction per cycle, but only if stalls can be avoided; in practice, throughput is something less than 1. Why is pipelining good?_
		We can increase the clock rate and throughput, even though throughput per cycle is decreased.

5) _An 8-kB (8192 bytes) direct-mapped cache has 16-byte lines. The system has 64-bit addresses numbered from 0 on the right to 63 on the left. Which bits are associated with the offset, index, and tag?_

6) _A 16-kB (16384 bytes) 4-way set-associative cache has 8-byte lines. The system has 64-bit addressed numbered from 0 on the right to 63 on the left. Which bits are associated with the offset, index, and tag?_

7) _A cache is 3-way associative. It has a 5-bit offset, a 12-bit index, and a 47-bit tag. How large is it?_

8) _A direct-mapped cache has four 16-byte lines. Integers on the system are 4-bytes. An 4x8 matrix is declared in C_: `int m[4][8];` _As if somebody was trying to make this problem easier, the addresses of the matrix just happens to be zero mod 16. A routine moves through the matrix in row-major order, doubling the value in every cell. All data needed to execute the loop, save the matrix itself, are either immediates or stored in registers. What is the miss rate of the cache for this operation?_

9) _A direct-mapped cache has four 16-byte lines. Integers on the system are 4-bytes. An 4x8 matrix is declared in C_: `int m[4][8];` _As if somebody was trying to make this problem easier, the addresses of the matrix just happens to be zero mod 16. A routine moves through the matrix in column-major order, doubling the value in every cell. All data needed to execute the loop, save the matrix itself, are either immediates or stored in registers. What is the miss rate of the cache for this operation?_

10) _A system has 16-kB pages, a 64-bit virtual address space, and a 36-bit physical address space. Assuming that page tables contain only physical page numbers—that is, no meta-data—and that physical page numbers are packed into the smallest number of 8-bit bytes that can hold them, how many bytes of memory are required to hold the entire page?_

11) _How many levels are required to implement a hierarchical page table with 4-kB pages, 8-byte page table entries, a 48-bit virtual address space, and a 40-bit physical address space?_

12) _A system has 4-level hierarchical page tables with 8-kB pages. Each application is allocated its own page table. A particular application directly uses memory that is mapped to three physical pages, their virtual addresses begin one each at the beginning of the virtual address space, the middle of the space, and the end of the space, such that three different pages are required at the second level (the level next to the root) of the page table. How much memory is required to store this page table?_