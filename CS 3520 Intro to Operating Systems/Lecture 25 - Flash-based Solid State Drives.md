---
tags:
  - Notes
  - CS3520
---
# Flash-based Solid State Drives (Chapter 44)
A __solid state drive (SSD)__ is made from __flash memory__—a silicon transistor technology. Unlike HDDs, there are no move parts—no spinning platters or mechanical arm.

After decades of HDD supremacy, SSD have become more popular than HDD for average use (HDDs still reign for mass storage needs). What are the consequences of this on file systems?
## NAND-based Flash
A transistor forms a __cell__ which stores a bit in a single-level cell or up to three bits in a trip-level cell.

To write a value, the cell must first be erased, setting all bits to 1. Only after a bit is set to 1 can it be set to 0. The need to _erase before write_ is important to understanding SSD performance characteristics.
## Data Organization
It's hierarchically organized
- Individual bits stored in __cells__
- __Page__ is typically 4KB
- __Block__ is typically 128KB and consists of multiple pages
- __Bank__ consists of multiple blocks
![[ssddataorganization.png]]
Warning: the words page and block have a different meaning for SSD than in other contexts like virtual memory or HDD.
## Basic Flash Operations
Flash operations are performed at the page/block level.

- __Read (page)__: Client provides page number to read
	- Relatively fast (e.g. 25$\mu s$)
	- Does not depend on location of page or previous page (_random access_ device)
- __Erase (block)__: Before programming, the block must be set to all 1
	- Orders of magnitude slower than read (e.g. 1.5$ms$)
- __Program (page)__: Writes the page by setting 1s to 0s where needed
	- Time is somewhere between a read and erase (e.g. 200$\mu s$)

These are in comparison to a HDD's rotational delay ($\approx66\mu s$) and seek time ($\approx 4ms$).

These are only latencies, you need to also consider transfer times.

_Example_: Assume we want to write to page 0.
![[ssdwriteexample.png]]

One drawback to SSDs is that of __wear out__, which is the issue that a flash block has a limited number of times (roughly 100k) it can be erased before it becomes unusable. The SSD mitigates this problem with __wear leveling__, letting blocks wear at the same pace
- Logic page address is independent of physical page on flash
- Every time a page is written, a new physical page is used to store the logic page
- In this way a logic page can be written to 100,000 times but every write is to a different physical location
## Logical Diagram of SSD
A flash controller virtualizes the flash (i.e. mapping logical address to virtual address) in the __Flash Translation Layer (FTL)__. 

On chip memory is required for caching and buffering of blocks and pages.
![[ssdlogicaldiagram.png]]
## Log-Structured File System (LFS)
We want to make writing efficient. The key idea is to accumulate writes into a large chunk and writing the chunk to contiguous space in disk sequentially, as to avoid random access whenever possible. How?
- Allocate a large segment in memory
- When requested to write to disk, LFS first _buffers_ all updates (including metadata) in a memory segment
- When the segment is full, the updates buffered there is written to disk in one long, sequential transfer to an _unused_ part of the disk. This only appending, NOT overwriting!
- Old content (which should be updated) left in the disk becomes garbage and should be removed via garbage collection
- Need to carefully track the locations of data and metadata of files/directories, as they may change after updates
## Log-Structured FTL
The large time cost of erasing a block before pages can be written is big. Not to mention we want to have wear leveling (meaning we have independence between virtual and physical addresses).

To fix this, we can combine the FTL and LFS into a __log-structured FTL__, which uses an in-memory table to map virtual to physical pages. On every write, the page is moved to a different physical location.
![[ssdlogstructuredftlexample.png]]

If the same logical page is written multiple times, the old versions of the page will remain in physical memory as garbage and thus unusable
![[ssdgarbagecollectionexample.png]]
__Garbage collection__ is the reclamation of dead blocks. In the example above, b1 and b2 can be moved to physical pages 6 and 7, then block 0 can be erased for reuse.

The mapping table can be very large. Assuming a 1TB SSD and 4 byte entry for each 4KB page, then the map is 1GB. A __hybrid mapping__ approach can map at either the page or block level, meaning far fewer blocks so less mapping is required.
## Example Performance of HDD vs SSD
![[ssdvshdd.png]]