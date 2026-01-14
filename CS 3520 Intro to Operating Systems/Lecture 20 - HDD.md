---
tags:
  - Notes
  - CS3520
---
# Hard Disk Drives (Chapter 37)
__HDD__ have been the main form of persistent data storage for decades. Most file systems were developed around their behavior. How do we store and access data on these disks?
## Interface
The interface for a drive is virtualized by the drive's controller.

From the OS's perspective, the __address space__ of the drive is divided into 512-byte blocks called __sectors__.

Writing to a block is _atomic_:
- Either write to block fully succeeds or it doesn't change anything
- No partial writes to block, even if power goes out in the middle

Multi-sector reads and writes are supported, but no guarantee of atomicity
- If power goes out during multi-sector write, __torn write__ is possible
- It's software's responsibility to handle torn writes.
## Geometry
__Platter__—circular hard surface where data is stored using magnetic persistence
__Surface__—a platter has a top and bottom surface, both can store data
__Track__—each circle around the center (a surface consists of thousands of tracks)
__Spindle__—the center of the platter which connects to a motor
__Disk arm__—moves the head across the platter to select a specific track
__Disk head__—transforms the magnetic field into electrical current
![[hddgeometry.png]]

This then has a view latencies
__Seek time__—time for disk arm to change position to the correct track
__Rotational delay__—time for sector to rotate under the disk head
![[hddlatency.png]]
$$T_{\text{I/O}}=T_{\text{seek}}+T_{\text{rotation}}+T_{\text{transfer}}$$

|                                     | Cheetah 15K.5 | Barracuda |
| ----------------------------------- | ------------: | --------: |
| Capacity                            |        300 GB |      1 TB |
| RPM                                 |        15,000 |     7,200 |
| Average Seek                        |          4 ms |      9 ms |
| Max Transfer                        |      125 MB/s |  105 MB/s |
| Platters                            |             4 |         4 |
| Cache                               |         16 MB |  16/32 MB |
| Connects via                        |          SCSI |      SATA |
|                                     |               |           |
| $R_{\text{I/O}}\ \text{Random}$     |     0.66 MB/s | 0.31 MB/s |
| $R_{\text{I/O}}\ \text{Sequential}$ |      125 MB/s |  105 MB/s |
There are two main ways software requests addresses
__Random__—software requests addresses in any order it chooses
- 1, 20, 5, 6, 25, 10
- Can result in very high seek time
__Sequential__—software requests addresses in increasing order
- 1, 2, 3, 4, 5, 6
- Only need to seek for the first access
## Scheduling
Multiple processes making concurrent requests can result in frequent seeking. Order of requests by an application can also increase seek time.

Solution is to use a scheduling policy. Maintain an ordered queue of I/O requests by track. There's
- __Shortest Seek Time First (SSTF)__—pick requests on the nearest track to complete first

| Requests (track numbers) | 1,20,5 | 6   | 25  | 4   | 10  | 3   | 2   | 40  |     |     |
| ------------------------ | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Requests serviced        | 1      | 5   | 6   | 4   | 10  | 3   | 2   | 20  | 25  | 40  |
- __SCAN (Elevator)__—the head moves across the tracks in order (sweep 0 -> n, sweep n -> 0, sweep 0 -> n, ...) serving requests along the way

| Requests (track numbers) | 1,20,5 | 6   | 25  | 4   | 10  | 3   | 2   | 40  |     |     |
| ------------------------ | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Requests serviced        | 1      | 5   | 6   | 20  | 25  | 10  | 4   | 3   | 2   | 40  |
- __F-SCAN__—a variant of SCAN, which freezes the queue to be serviced when it's doing a sweep (i.e. moving from track 0 -> n or from n -> 0); more fair

| Requests (track numbers) | 1,20,5 | 6   | 25  | 4   | 10  | 3   | 2   | 40  |     |     |
| ------------------------ | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Requests serviced        | 1      | 5   | 20  | 25  | 6   | 4   | 10  | 3   | 2   | 40  |
- __C-SCAN (Circular Scan)__—only sweeps from outer-to-inner and then resets at the outer track to begin again; more fair

| Requests (track numbers) | 1,20,5 | 6   | 25  | 4   | 10  | 3   | 2   | 40  |     |     |
| ------------------------ | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Requests serviced        | 1      | 5   | 6   | 20  | 25  | 3   | 4   | 10  | 40  | 2   |