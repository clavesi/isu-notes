---
tags:
  - Notes
  - CS3520
---
# Address Spaces and Address Translation (Chapters 13 & 15)
## Single Programming (Mono Programming)
Process' state (workspace): main memory (larger) and registers (smaller)

The main memory is divided between the OS and user processes. Addresses assigned statically (at compile time).

Too simple for general-purpose computers but still used in simple (single program) embedded systems.
![[monoprogramming.png]]
## Multi-programming/Multi-tasking
Multiple processes run concurrently

These processes have to share main memory
- Why? — When we switch processes, we can save the data in registers, but can we save the data in main memory?

There's a problem with sharing the main memory. Simplest scheme is to assign contiguous regions of memory. However, this becomes costly when a process needs to grow its memory.
![[multiprogramming.png]]
## The Reality: OS Developer's View of Memory
The reality is much more messy
- Memory can become fragmented
- Unused code/data doesn't need to be in physical memory
- Not every process will fit in memory, thus use disk for extra storage
![[memoryreality.png]]
## The Ideal: Application Programmer's View of Memory
A process' view (an application programmer's view) of memory is called its __address space__

The address space is an abstraction of the physical memory, with some assumptions
- Address space starts at 0
- Address space is contiguous
- All address available at any time

At the top are static items (e.g. code, global variables, and constants)

Processes have two forms of dynamic memory: __heap__ and the call __stack__. Because they both need to grow an unknown amount, it is logical to place them on opposite ends of the address space.
![[memoryideal.png]]

![[heapandstackaddresscex.png]]
## Address Translation
__Memory virtualization__ — processes have abstract view of memory (their address space) but share single physical memory
__Address translation__ — translate process address into physical address

How?
To solve the problem of CPU virtualization, we used __limited direct execution__—context switch to kernel mode then returns to user mode. Address translation is conceptually similar, but memory accesses happen every instruction, thus it's not realistic to trap on every access. Efficient address translation requires additional hardware support—__hardware-based address translation__.

We will use a few assumptions, for now at least
- A process' address space must be placed contiguously in physical memory
- The size of the address space is not too big; it is less than the size of physical memory
- Each address space is exactly the same size
![[vmtopmmapping.png]]
### Hardware-based Translation (Dynamic Relocation) Method: Base and Bounds
The __base and bounds__ method requires two CPU registers
- __base__—points to start of process in physical memory
- __bounds__—points to maximum legal address for process
When an instruction is executed, all addresses get translated by hardware such that
$$\text{physical address}= \text{virtual address} + \text{base}$$
Bounds are used in one of two ways:
- Bounds specify the virtual bounds: if virtual address > bounds, access is illegal and so trap to kernel
- Bounds specify the physical bounds: if physical address > bounds, access is illegal and so trap to kernel

Allows __dynamic relocation__ of process memory
### MMU
The hardware responsible for the translation is the __Memory Management Unit (MMU)__. It is typically part of the CPU but sits between the core and the address bus. It translates all addresses between the CPU and main memory.

```
128: mov 1000, %eax
```
1. Assume base: 32,768 and bounds: 128K
2. Program Counter (PC) is incremented to 128
3. CPU begins fetching instruction by reading from address 128
4. MMU checks 128 < bounds (valid virtual address); translates 128 to 32,896 = 32768+128 and memory is read
5. CPU decodes instruction and requests a read from address 1000
6. MMU checks 1000<bounds (valid virtual address); translates 1000 to 33768=32768+1000 and memory is read
7. CPU finishes execution of instruction

Memory access out of bounds results in a trap and the OS typically terminates the process
### Hardware Requirements

| Hardware Requirement                                  | Common Implementation                            |
| ----------------------------------------------------- | ------------------------------------------------ |
| Privilege mode                                        | Kernel mode                                      |
| Base and bounds registers                             |                                                  |
| Translate virtual address                             | MMU intercepts all addresses between CPU and bus |
| Privileged instructions to update base and bounds     | Write to registers (kernel mode)                 |
| Privileged instructions to register exception handles | Write to interrupt vector table (kernel mode)    |
| Ability to raise exceptions                           | Trap when read out of bounds                     |
### Putting Together: Limited Direction Execution (Dynamic Relocation)
![[lde1.png]]
![[lde2.png]]
![[lde3.png]]


