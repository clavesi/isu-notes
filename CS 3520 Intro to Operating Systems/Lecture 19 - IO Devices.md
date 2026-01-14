---
tags:
  - Notes
  - CS3520
---
# I/O Devices (Chapter 36)
Computers aren't very useful without Input and Output. I/O is tremendously slower than the CPU and our goal is to keep the CPU busy. We have seen multiprogramming as an example of how to achieve this.

How should computers and OSes be organized to perform I/O efficiently?

The Main System Bus
![[iomainbus.png]]

Bus Hierarchy: Prototypical System Architecture
![[iobushierarchy.png]]
- PCI: Peripheral Component Interconnect
- SCSI: Small Computer System Interface
- SATA: Serial Advanced Technology Attachment
- USB: Universal Serial Bus

Modern System Architecture
![[iomodernsystemarchitecture.png]]
- DMI: Direct Media Interface (Intel)

Hardware Device
![[iohardwaredevice.png]]
## How OS Interacts with Device
### Polling (Programmed I/O)
```cpp
while (Status == Busy); // wait until device is not busy
write data to Data register
Write command to Command register
						// start the device and execute command
while (Status == Busy); //wait until device is done with the request
```
### Interrupts
Quick note, in the following tables, the number of columns of each CPU type don't mean anything here. In the notes, they're like 5 long, but I don't think it's actually indicative of anything. Just shows time passing. I shortened it so that it doesn't have a scrollbar when needed.

Without interrupts - P means CPU is polling (spinning loop)

| CPU  | 1   | 1   | 1   | 1   | P   | P   | P   | P   | 1   | 1   | 1   | 1   |
| ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Disk |     |     |     |     | 1   | 1   | 1   | 1   |     |     |     |     |
With interrupts - CPU can be switched to running process 2 during I/O

| CPU  | 1   | 1   | 1   | 1   | 2   | 2   | 2   | 2   | 1   | 1   | 1   | 1   |
| ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Disk |     |     |     |     | 1   | 1   | 1   | 1   |     |     |     |     |
### Direct Memory Access (DMA)
Without DMA - C means CPU is copying

| CPU  | 1   | 1   | 1   | C   | C   | C   | 2   | 2   | 2   | 1   | 1   | 1   |
| ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Disk |     |     |     |     |     |     | 1   | 1   | 1   |     |     |     |
With DMA

| CPU  | 1   | 1   | 1   | 2   | 2   | 2   | 2   | 2   | P   | 1   | 1   | 1   |
| ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DMA  |     |     |     | C   | C   | C   |     |     |     |     |     |     |
| Disk |     |     |     |     |     |     | 1   | 1   | 1   |     |     |     |
## Methods of Device Interaction
Two methods:
- Explicit privileged I/O instructions, e.g., in and out (x86)
- Read/Load instructions to specific addresses (representing device registers), known as memory-mapped I/O
## Fitting Into OS: Device Drivers and Abstraction Levels
![[iodevicedriversandabstractionlevels.png]]
## Putting It Together
![[ioputtingittogether.png]]
