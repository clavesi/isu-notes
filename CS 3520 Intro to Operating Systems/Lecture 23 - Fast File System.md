---
tags:
  - Notes
  - CS3520
---
# Fast File System (Chapter 41)
The original UNIX file system had a very poor performance (used only 2% of disk bandwidth).

The most significant physical limitation is the difference between random and sequential latencies. Optimizations need to take the disk into account. So, how do we improve the file system performance?

A consequence of fragmentation:
- Block based allocation means files can become spread out over the disk
- The best performance is when files are written to contiguous memory.

A __cylinder__ is a set of tracks near each other on the drive
![[cylindergroup.png]]

Because most hard drives don't provide enough information to choose cylinder groups, most file systems are organized by __block groups__—consecutive portions of the disk's address space.
## The Berkeley Fast File System (FFS)
The basic principle is to _keep related stuff together_
![[ffsprinciple.png]]

Each block group has a copy of superblock (S), inode blocks, and data blocks.
Two heuristics to improve performance are:
- Try to allocate data blocks for a file in the same block group as the files inode
- Try to locate files that are together in a directory in the same block group
### Path Locality
FFS heuristics are based on __path locality__—consecutive file accesses are likely to be to file paths that are near each other.
### Large File Exception
Large file will completely fill block group, preventing files in same directory to be in the same group.
Heuristic: After blocks are allocated into the first block group (i.e. the 12 direct pointers), FFS places the next "large chunk" (i.e. those pointed to by the first indirect block) in another block group.
### Sub-Block
Block size is 4KB, but most of small files have size <2K. This leads to internal fragmentation!

For small files, allocate smaller blocks (512KB), called __sub-blocks__. Writing small blocks in inefficient (more frequent positioning); for better efficiency, buffer writing until there are large block(s) of data to write.