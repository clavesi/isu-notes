---
tags:
  - Notes
  - CS3520
---
# Crash Consistency (Chapter 42)
The problem of __crash consistency__
- Power loss or system crash can happen at anytime between two wires to disk, thus on-disk state may only be partially updated
- File system has inconsistent state when system reboots
How do we recover from failure?

_Example_: append a single block of data to an existing file.
This requires writing new new data block, updating inode, and updating bitmap. For performance, blocks may be written to the disk in any order (e.g. caching and write buffering).
![[crashandconsequencesexample.png]]

_Scenario 1_: Just data block `Db` is written—data is on disk but no inode points to it, as if write never happened, from perspective of crash consistency this is _not a problem_.

_Scenario 2_: Just inode `I[v2]` is written—inode points to data block that has not been written, result is _garbage data_ in file.

_Scenario 3_: Just updated bitmap `B[v2]` is written—bitmap indicates data block is allocated but no inode points to it, the data block will never be freed from memory—__space leak__.

_Scenario 4_: Only inode and bitmap are written to disk—inode and bitmap are consistent, but data has garbage.

_Scenario 5_: Only inode and data block are written to disk—the bitmap has not been updated to allocate the data block, in future data block could be overwritten.

_Scenario 6_: Only bitmap and data block are written to disk—space is allocated but not used, will never be freed.
## File System Checker
First strategy, let inconsistencies happen and then fix them later (when rebooting).

Unix tool `fsck` (file system check) is used to check and fix file system on boot.
Steps to check and recover file system:
- Superblock—check superblock, basic sanity check that number of allocated block is not greater than the file system size.
- Free blocks—scan inodes, indirect blocks and double indirect blocks to construct a correct version of bitmaps
- Inode state—check each inode for corruption
- Inode links—scan directories to make correct count of links to inodes
- Duplicates—check for duplicate pointers, where two inodes point to the same block
- Bad blocks—check for clearly wrong pointers, for example, they point out of range
- Directory checks—check for directory corruption, for example directory hierarchy should be a tree
Disadvantage—need to check entire file system, slow for big systems
## Journaling (Write-ahead Logging)
Second strategy, before making any change to the file system, first store a note to the disk about what operations are about to be performed.

Write ahead of the operation into a log, called __write-ahead logging__ or __journaling__. If crash occurs, you know from the log exactly what needs to be checked and fixed, thus no need to scan entire file system for errors.

For a file system organization with journal, assume the use of groups (like in Fast File System), an extra region is set aside for a journal.
![[filesystemorganizationwithjournal.png]]
### Physical Logging
In __physical logging__ the complete contents of the update are first written to a log.
#### Protocol (version 1)
1. Journal write—write the full metadata and data to be updated  (inode, bitmap, and data block) to log
2. Checkpoint—write the metadata and data to their final locations in the file system
![[crashconsistencyphysicallogging.png]]

_What happens when crash during write to journal?_
The journal entry is written in a transaction (e.g. `TxB, I[v2], B[v2], Db, TxE`) where `TxB` is transaction begin and `TxE` is transaction end.

If blocks are written in order, one after the other, you can simply check for `TxE` for completion of journaling.

Problem: to speed up file system, blocks can be written out of order
![[crashconsistencytransactionproblem.png]]

_Two Step Solution_
1. Write everything except for `TxE`
2. Write `TxE` when done
![[crashconsistencytransactionsolutionstep1.png]]

This solution gives us an updated protocol
#### Protocol (version 2)
1. Journal write—write the contents of the transaction (`TxB`, metadata, and data)
2. Journal commit—write the transaction commit block (`TxE`)
3. Checkpoint—write the metadata and data to their final locations in the file system
![[crashconsistencyprotocol2timeline.png]]

For recovery, there's two cases
1. If crash happens before transaction is written to log, simply ignore the pending update, the file system is in a consistent state
2. If crash happens after commit to log, but before checkpoint complete, then during reboot, replay every committed transaction in order
	1. Doesn't matter when during checkpointing the crash occurs, some of the replayed transactions will just repeat what is already done on the disk and the end result is a consistent file system.
![[crashconsistencyprotocol2recovery.png]]
##### Increase Performance
###### Batching Log Updates
Logging can create a lot of disk traffic.

Suppose a directory gets modified several times to write to multiple files, every modification requires logging the directories inode, writing the same block over and over.

Some file systems use buffering so that multiple updates go into one global transaction.

All writes within a time period (e.g. 5 seconds) are combined into a single transaction.
![[crashconsistencyprotocol2batchupdate.png]]
###### Limiting Log Size
The log continues to grow with every transaction, which can fill the disk.
![[crashconsistencyprotocol2limitlogsize.png]]
Idea: transactions only need to replay when crash happens during checkpointing. After checkpoint is complete, the transaction can be removed.

Write transactions into a circular log (new transactions written over old freed transactions). Journal superblock points to the first and last valid transaction in the circular log. When a checkpoint completes, first transaction is freed by changing pointer to the next transaction.
![[crashconsistencyprotocol2circularlog.png]]

This leads us to the next protocol version...
#### Protocol (version 3)
1. Journal write—write the contents of the transaction (`TxB`, metadata, and data)
2. Journal commit—write the transaction commit block (`TxE`)
3. Checkpoint—write the metadata and data to their final locations in the file system
4. Free—mark the transaction free in the journal by updating the journal superblock

We have now reduced the time to recover (_replay_) and the size of the log (_free_), but normal operations of the file system are still slow.

We need to write everything to the journal first, which is doubling our write traffic.
- Idea: reduce writes to log by only logging metadata (bitmaps and inodes) and not data blocks, the data blocks are written directly to the file system.
- Question: when to write the data blocks to make the file system recoverable?
This addition gives us our next protocol version
#### Protocol (version 4)
1. Data write—write the data to final location and wait for completion
2. Journal write—write the contents of the transaction (`TxB`, metadata, and data)
3. Journal commit—write the transaction commit block (`TxE`)
4. Checkpoint—write the metadata and data to their final locations in the file system
5. Free—mark the transaction free in the journal by updating the journal superblock
![[crashconsistencyprotocol4timeline.png]]

There are still some tricky corner cases when deleting files/directories:
User creates directory
![[crashconsistencyprotocol4createdirectory.png]]
User deletes directory and creates a new file that reuses the inode block
![[crashconsistencyprotocol4deletedirectory.png]]

The system crashes before checkpointing the above journal, thus the data block of the new file `bar` is overwritten!
Solution: never reuse data block before the delete transaction is checkpointed; revoke the transactions of the deleted file/directory