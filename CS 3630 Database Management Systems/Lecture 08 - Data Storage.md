---
tags:
  - Notes
  - CS3630
---
# Data Storage
A typical DBMS has a layered architecture.
![[6layerdbms.png]]
This specific 6-layer model does not show the concurrency control and recovery components that would need to be considered for the bottom four layers. This is one of several possible architectures, with each system having its own variations.

A DBMS deals with a very large amount of data. How does a computer system store and manage very large volumes of data? What representations and data structures best support efficient manipulations of this data?
## Storage Hierarchy
![[physicalstorage.png]]
![[datasotrage.png]]

cylinder->track->sector
Access time
- Seek time
- Rotation time
- Transfer time
Performance improvement does not match
- Microprocessors: 50% or more
- Disk access times: 10%
- Disk transfer rates: 20%
### Redundant Array Independent Disk (RAID)
A hard drive is mechanical—slow and easy to fail.
RAID uses a number of disks which are organized to appear as a single one to an OS.
- Aggregate disk capacity
- Increase I/O throughput through data striping
- Improve reliability through redundancy
Everything in RAID is usually redundant (power supplies, fans, temperature sensors, controllers, etc.). Some well known configurations
- RAID 0: striping, no mirrorings or parity
![[RAID0.png]]
	RAID 0 implements a striped disk array where the data is broken down into blocks and each block is written to a separate disk drive.
	- PRO: I/O performance is greatly improved by spreading the load across many channels and drives.
	- CON: NOT fault-tolerant
	- Applications: video editing and other high-speed applications
- RAID 1: mirroring
![[RAID1.png]]
	Each data item is duplicated on two disks (mirror)
	- PRO: 1W/2R possible per mirrored pair, sustain simultaneous disk failures
	- CON: inefficient—100% overhead of disk space.
	- Applications: accounting and other mission critical applications
- RAID 2: bit-level striping with parity coding
- RAID 3: block-level striping with distributed parity coding
![[RAID3.png]]
	Each data block is subdivided ("striped") and written on the data disks. Stripe parity is generated on Write and recorded on the parity disk and checked on Reads.
	- PRO: high R/W rate, disk failure has an insignificant impact on throughput, low ratio of ECC
	- CON: Controller design is fairly complex, need on-the-fly disk rebuild in case of drive failures
## Storing Databases
A database contains a number of tables. A table contains a number of records. A record has a unique identifier called a _record id_, or _rid_. Records can be stored in files based on the underlying OS or stored directly to disk blocks bypassing file systems (raw devices).
![[storagedatabase.png]]
### Disk Manager
A __disk manager__ has physical storages organized into __pages__ of equal size. There is a mapping between the page id and its physical location. Given a page id, find its physical location (e.g. disk id + cylinder + sector).
For each page, remember whether it's used or free. Allocate/de-allocate a page. Read/Write a page.
Typical APIs will have
- `AllocatePage()/FreePage(pID)`
- `ReadPage(pID)/WritePage(pID, pageContent)`
![[diskmanager.png]]
### Access Manager
The __access manager__ is the mapping between the record id (db:table:rid) and the page id. Given a rid, find the id of the page where this record is stored.
To manage records, need to be able to arrange and retrieve them from a page.
Typical APIs will have
- `CreateDB(name)`
- `CreateTable(DB, tName, field[])`
- `ReadRecord(DB, tName, rID)`
- `WriteRecord(DB, tName, rID, r)`
- `DeleteRecord(DB, tName, rID)`
- `Append(DB, tName, record)`
- Indexing
![[accessmanager.png]]![[accessmangermapping.png]]

How to store a record? _Record format_
- Fixed length
	- Field types and lengths are stored in system catalogs
![[recordformatfixed.png]]
- Variable length
	- Two alternative formats (number of fields is fixed)
![[recordformatvariable.png]]

How to arrange records in a page? _Page format_
- Manage records within a page
	- Partition a page into a number of slots, each holding one record
	- Record the number of records (total = PageSize/RecordSize)
	- How to store records among slots?
		- Solution 1: PACKED
			- Need a variable $N$ to record the number of slots being used.
			- Free slot starts from $N+1$.
			- When appending a new record, allocate slot $N+1$, then $N\text{++}$.
			- When deleting a record at slot $i$, move the last record to the slot $i$. If sorted, all records after slot $i$ must be moved up.
			![[pageformatpacked.png]]
		- Solution 2: UNPACKED
			- Need a bitmap to record if a slot is occupied or not
			- If $\text{bit}[i]=1$, slot $i$ is occupied
			- When inserting a record, search the bitmap to find a bit that is $0$, then allocate the corresponding slot for the record
			- When deleting a record, simply reset the corresponding bit
			![[pageformatunpacked.png]]
- To handle variable length records for page formats
	- Maintain a directory of slots, which is a number of entries
	- Each record stored in the page occupies one entry, which keep the information of the record, i.e., (record offset, record length)
	- Implementation issues: bits for pointer, record spanning multiple pages, memory holes created after repeated insert and delete operations
	![[pageformatvariablelength.png]]

How to manage pages for a file? _File formats_
- Manage pages within a file/table, different file formats
	- Heap File: Suitable when typical access is a file scan retrieving all records
	- Sorted File: Best if records must be retrieved in some order, or only a "range" of records is needed
	- Hashed File: Good for equality selections
- The cost factors (ignoring CPU costs for simplicity)
	- $P$: the number of data pages
	- $R$: the number of records per page
	- $D$: (average) time to read or write disk page
	- Measuring the number of page I/O's ignores gains of pre-fetching blocks of pages; thus, even I/O cost is only approximated
Let's look more at heap files:
- The data in a heap file is not ordered
	- So how do we find a page that has some free space and how do we find the free space inside a page?
- There are two types of implementations:
	- Link-Based
		- To insert a record, one searches the pages with free space and find the one that has sufficient space
			- Many pages may contain some tiny free space
			- A long list of pages may have to be loaded in order to find an appropriate one
		![[heappagelist.png]]
	- Directory-Based
		- The directory is a collection of pages
			- Each page contains a number of entries
			- Each entry contains a pointer-linking to the page and a variable recording the free space (and something else such as the largest continuous space)
		- The number of directory pages is much smaller than that of data pages
			- So the directory pages can be loaded all in main memory
			- Let's say each entry takes 5 bytes. Then a header page can hold up to PageSize/5 entries. Given $N$ data pages, it takes $N\times 5$/PageSize header pages. Note that PageSize is usually at least 4kb.
		![[heapfiledirectory.png]]
- The associated costs of heap files are
	- _Scan_: $P\cdot D$
	- _Search with equality selection_: If a selection is based on a candidate key, on average, we must scan half the file, assuming that the record exists $0.5\cdot P\cdot D$
	- _Search with range selection_: The entire file must be scanned. The cost is $P\cdot D$
	- _Insert_: Assume that records are always inserted at the end of the file. We fetch the last page in the file, add the record, and write the page back. The cost is $2D$
	- _Delete_: The cost also depends on the number of qualifying records. The cost is $\text{search cost} + D$

![[managerreview.png]]
### Buffer Manager
The __buffer manager__
![[buffermanager.png]]
The size of a frame is equal to the size of a disk page. Two variables associated with each frame/page:
- `pin_count`: number of current users of the page
- `dirty`: whether the page has been modified since it has been brought into the buffer pool

When a page is requested
- If a requested page is not in the buffer pool
	- Choose a frame for _replacement_ if the buffer is full
	- If the frame is dirty, write it to disk
	- Read the requested page into the chosen frame
- Pin the page and return its address to the requester
	- Pinning: Incrementing a `pin_count`
	- Unpinning: Release the page and the `pin_count` is decremented
- Page is chosen for replacement by a _replacement policy_
	- Least-recently-used (LRU): based on time of last reference
	- First-In-First-Out (FIFO): based on time of reading the page in
	- Last-In-First-Out (LIFO): based on time of reading the page
	- Most-recently-used (MRU): based on time of last reference
	- etc.