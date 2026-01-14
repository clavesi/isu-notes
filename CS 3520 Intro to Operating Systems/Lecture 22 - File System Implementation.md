---
tags:
  - Notes
  - CS3520
---
# File System Implementation (Chapter 40)
There are many possible approaches to making a file system. You need to understand a file's data structure, directories and free space, and how _access_ (read/write) is implemented.

We'll look into a very simple file system.
## Very Simple File System (VSFS)
The disk is divided into fixed sized blocks (e.g. 4KB). A few blocks are reserved for file system metadata and the rest stores the data of the files.
![[vsfsdiskblocks.png]]

With memory, we explored base and bounds (contiguous allocation) or paging. File systems have a similar choice (blocks are like pages).
__Contiguous allocation__ has the problem of _external fragmentation_ and __block allocation__ has the problem of _internal fragmentation_.
Block allocation usually wins because internal fragmentation is less of a problem and block allocation is much more efficient in allocating and resizing files.
![[vsfsblockallocation.png]]

The metadata is split into
- __inodes__ (I) contains information about a particular file
	- For example,![[vsfsmetadatainode.png]]
- __Data bitmap___ (d) stores which blocks are free /used in the data region
- __inode bitmap__ (i) stores which blocks are free/used in the metadata region
- __Super block__ (S) contains information about the file system
![[vsfsmetadata.png]]
## Indexing
There are two ways of indexing
- In __direct indexing__, the inode for a file has pointers to the data blocks of the file.
	- Suppose an inode has 15 block pointers and blocks are 4KB, what is the largest possible file size? $15\cdot 4\text{KB}=60\text{KB max file size}$.
- An __indirect pointer__ points to an inode with more pointers. Suppose pointers are 8 bytes and block size is 4KB, then a block can hold 512 pointers.
	- With one level of indirection, the previous example has: $15\cdot 512\cdot 4\text{KB}\approx 30 \text{MB max file size}$
![[vsfsindirect.png]]
	- A __double indirect__ means two levels of indirection
![[vsfsdoubleindirect.png]]
	- __Triple indirect__ means three levels of indirect
![[vsfstripleindirect.png]]

The head inode can also combine multiple levels of indirection (i.e. have pointers that are one, double, and triple indirect)
![[vsfsmultiindirect.png]]
## Common Observations

| Most files are small                 | 2K is the most common size                       |
| ------------------------------------ | ------------------------------------------------ |
| Average file size is growing         | Almost 200K is the average                       |
| Most bytes are stored in large files | A few big files use most of space                |
| File systems contain lots of file    | Almost 100K on average                           |
| File systems are roughly half full   | Even as disks grow, file systems remain 50% full |
| Directories are typically small      | Many have entries, most have 20 or fewer         |
### Example: Reading a File
How do we _read_ from the file `/foo/bar`?
1. `fd=open("/foo/bar")`
	1. inode number for root directory is well known: read "root inode" and get the location of root data
	2. Read "root data" to get inode number for `/foo`
	3. Read "foo inode" to get location of "foo data"
	4. Read "foo data" to get inode number for `/foo/bar`
	5. Read "bar inode" and bring the metadata of `/foo/bar` to main memory
2. `read(fd, ...)`
	1. Read "bar inode" to get the location of the first data block of `/foo/bar` (i.e. "bar data[0]")
	2. Read "bar data[0]"
	3. Update last access time at "bar inode"
	4. Read "bar inode" to get the location of the second block of `/foo/bar` (i.e. "bar data[1])
	5. Read "bar data[1]"
	6. Update last access time at "bar inode"
	7. ...

![[vsfsexamplereadfile.png]]
### Example: Creating and Writing File
How do we _create_ file `/foo/bar`?
1. Read "root inode" (i.e. inode for `/`) to get location of `/`
2. Read data block of `/` (i.e. root data) to get inode number of `/foo`
3. Read "foo inode" to get location of `/foo`
4. Read `/foo` (i.e. "foo data") to read inode bitmap to find an empty inode, denoted as "x" and update the bitmap; add a pair ("bar", "x") to "foo data"
5. Read "bar inode" (i.e. inode with number "x") and initialize it
6. Update last access time at "foo inode"

How do we _write_ to file `/foo/bar`?
 1.  Read "bar inode"
 2. Read data bitmap to find an empty data block "x" and update the bitmap
 3. Write to data block "x" (i.e. "bar data[0]")
 4. Add block "x" to "bar inode"
 5. Update the last access time at "bar inode"
 6. Read "bar inode"
 7. Read data bitmap to find an empty data block "y" and update the bitmap
 8. Write to data block "y" (i.e. "bar data[1]")
 9. Add block "y" to "bar inode"
 10. ...

![[vsfsexamplecreateandwritefile.png]]
## Basic Performance Improvements
__Caching__—hold popular blocks to decrease number of times blocks are read from disk.

__Write buffering__—batch multiple updates into a smaller set of I/O operations.