---
tags:
  - Notes
  - CS3520
---
# Segmentation (Chapter 16)
## Limitations of Base-and-Bounds
Base and bounds requires direct translation from a __whole address space__ to physical memory. This assumes the program knows in advance how much dynamic memory will be required and thus any growing a process's memory  dynamically is very difficult. How do we remove these limitations of physical memory from address space?

What happens when an address space is full? Using base and bounds, a process needs to be copied to a larger region in memory and all pointers to stack need to be updated.
![[baseandboundsfull.png]]

>[!example] Example Address Space in Linux
>```c
>#include <stdio.h>
>#include <stdlib.h>
>int main(int argc, char *argv[]) {
>	printf("code %p\n", main);
>	printf("heap %p\n", malloc(1));
>	printf("stack %p\n", &argc);
>	return 0;
}
>```
>```
>code  0x401136       = 4,198,710
>heap  0x1d096b0      = 30,447,280
>stack 0x7ffc6a46bf4c = 140,722,091,507,532
>```
>That's 140TB of address space size!

The allowed address space can be very large and the size of the actually used part can change very dynamically!

So we want to remove the physical limitations from the address space.
- Make the address space massive  (up to limits of addressable size).
- Program doesn't need to declare in advance how much memory it will need.
- Address space doesn't need to be modified dynamically.
- Known as a __sparse address space__ (mostly unused).
## Segmentation
How to allow for sparse address space in physical memory? We use __segmentation__, meaning we can locate parts of the address space independently in physical memory.

The address space is divided into 3 segments: Code (and static data), Heap, and Stack. Use registers for the start and size of each segment.

| Segment | Base Register | Size Register |
| ------- | ------------- | ------------- |
| Code    | 323K          | 2K            |
| Heap    | 34K           | 2K            |
| Stack   | 28K           | 2K            |
![[segmentationhardware.png]]

How do we then go and translate addresses?
![[segmentationtranslation.png]]
```c
// SEG_MASK = 0x3000
// SEG_SHIFt = 12
// OFFSET_MASK = 0x0fff

// get top 2 bits of 14-bit VA
Segment = (VirtualAddress & SEG_MASK) >> SEG_SHIFT
// now get offset
Offset = VirtualAddress & OFFSET_MASK
if (Offset >= Bounds[Segment])
	RaiseException(PROTECTION_FAULT)
else
	PhysAddr = Base[Segment] + Offset
	Register = AccessMemory(PhysAddr)
```

What if physical memory runs out of space for a segment and needs to relocate it? Will pointers in the program need to be updated?
No, address space does not depend on where segments are located in physical memory. Only the base and bounds register changes.
### Independent Direction of Segment Growth
We can even allow segments to grow in different directions. A set of registers can indicate if a segment grows up or down.

| Segment | Base Register | Size Register | Grows Positive? |
| ------- | ------------- | ------------- | --------------- |
| Code    | 323K          | 2K            | 1               |
| Heap    | 34K           | 2K            | 0               |
| Stack   | 28K           | 2K            | 1               |
![[segmentationdirection.png]]
### Sharing
Protection registers can enable __sharing__.
Example: two processes are executing the same code. If code segment is read-only, there's no danger of processes corrupting each other.

| Segment | Base Register | Size Register | Grows Positive? | Protection   |
| ------- | ------------- | ------------- | --------------- | ------------ |
| Code    | 323K          | 2K            | 1               | Read-execute |
| Heap    | 34K           | 2K            | 0               | Read-Write   |
| Stack   | 28K           | 2K            | 1               | Read-Write   |
![[segmentationsharing.png]]
### Free Memory
Segments are in contiguous regions of physical memory. To allocate a new segment, the OS must keep a list of free memory. The simple solution is a linked list of free regions of memory.

On new allocation, search for first open spot that has sufficient memory (__first fit__ strategy). __Best fit__ strategy searches for smallest region of free memory that will fit the segment.
![[segmentationfreememory.png]]
### Fragmentation
Segments are in contiguous regions of physical memory. Gaps result in __external fragmentation__ meaning we're wasting physical memory. These gaps are not big enough to fit a full segment, so they can't be used. We can use __compaction__ to reclaim the fragments.
![[segmentationfragmentation.png]]