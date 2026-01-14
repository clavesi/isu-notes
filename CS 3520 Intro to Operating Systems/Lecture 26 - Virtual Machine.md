---
tags:
  - Notes
  - CS3520
---
# Virtual Machine (Appendix B)
A primary purpose for virtual machines is to consolidate multiple OSes onto fewer hardware platforms, lowering cost and ease administration.

Accesses to applications that only run on a different platform, e.g., run Linux application on Windows host.

Isolated and reproducible environment for testing and debugging.

More flexible and secure sharing of resources (e.g. cloud computing).
![[cloudcomputinghierarchy.png]]
## VMM
A __virtual machine monitor (VMM)__ (also called a __hypervisor__) creates the illusion of being hardware to an OS above it. We don't want to modify the OS to run on a VMM, _transparency_ is a major goal of VMM.
![[vmmtiers.png]]

OS achieves virtualization through limited direction execution, e.g. context switching between processes. VMM also operates on limited directed execution, since there's a need to context switch (or "machine switch") between virtual machines.

To achieve a machine switch, VMM must save entire machine state of one OS and restore state for state being switched into.
## Problem: OS Privilege
A problem is that the OS normally operates in kernel mode allowing it to execute all privileged instructions.

The standard system call

| Process                                   | Hardware                                       | OS                                                      |
| ----------------------------------------- | ---------------------------------------------- | ------------------------------------------------------- |
| 1. Execute instructions (add, load, etc.) |                                                |                                                         |
| 2. System call: Trap to OS                |                                                |                                                         |
|                                           | 3. Switch to kernel mode; Jump to trap handler |                                                         |
|                                           |                                                | 4. In kernel mode; Handle system call; Return from trap |
|                                           | 5. Switch to user mode; Return to user code    |                                                         |
| 6. Resume execution (@PC after trap)      |                                                |                                                         |
In the standard configuration, it's safe for a trap to execute in kernel mode because the OS installed the trap handlers at boot time. There's only one OS who controls the whole system.

The difference on virtual machines is the VMM installed the trap handlers. There could be many OSes, none of which control the whole system. Only the VMM should control the whole system.
![[vmtraphandler.png]]

_How does the VMM know what to do with the trap?_
When the guest OS boots, it tries to install trap handlers by writing them into specified memory locations. The VMM knows where in memory the guest OS trap handlers are located. When the VMM trap handler executes, it calls the guest OS trap handler. When the guest OS trap handler returns from trap, it returns into the VMM trap handler which performs the actual return-from-trap into the application.

_What stops the guest OS trap handler from executing instructions that overwrite the VMM instructions?_
Before calling guest OS trap handler, VMM reduces the privilege mode (some processors have an additional __supervisor mode__). When the OS executes privileged instruction, a trap occurs giving VMM control. The guest OS executing return-from-trap is also a privileged instruction, which is how control returns to VMM trap handler.

System Call with VMM

| Process                              | Hardware                                                                               | VMM                                                             |
| ------------------------------------ | -------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| 1. System call: Trap to OS           |                                                                                        |                                                                 |
|                                      |                                                                                        | 2. Process trapped: Call OS trap handler (At reduced privilege) |
|                                      | 3. OS trap handler: Decode trap and execute syscall; When done: issue return-from-trap |                                                                 |
|                                      |                                                                                        | 4. OS tried return from trap: Do real return from trap          |
| 5. Resume execution (@PC after trap) |                                                                                        |                                                                 |
## Memory Virtualization Virtualization
![[memoryvirtualizationvirtualization.png]]

Standard Address Translation Flow on TLB Miss
Assume software managed page tables (i.e. in memory and managed by the OS)
For OSes, it's

| Process                                                                                       | OS                                                                                                                             |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 1. Load from memory: TLB miss: Trap                                                           |                                                                                                                                |
|                                                                                               | 2. OS TLB miss handler: Extract VPN from VA; Do page table lookup; If present and valid: get PFN, update TLB; Return from trap |
| 3. Resume execution (@PC of trapping instruction); Instruction is retried; Results in TLB hit |                                                                                                                                |
While with a VMM

| Process                                                                              | OS                                                                                                                             | VMM                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Load from memory: TLB miss: Trap                                                  |                                                                                                                                |                                                                                                                                                                                                |
|                                                                                      | 2. OS TLB miss handler: Extract VPN from VA; Do page table lookup; If present and valid: get PFN, update TLB; Return from trap | 2. VMM TLB miss handler: Call into OS TLB handler (reducing privilege)                                                                                                                         |
|                                                                                      | 3. OS TLB miss handler: Extract VPN form VA; Do page table lookup: If present and valid, get PFN, update TLB                   |                                                                                                                                                                                                |
|                                                                                      |                                                                                                                                | 4. Trap handler: Unprivileged code trying to update the TLB; OS is trying to install VPN-to-PFN mapping; Update TLB instead with VPN-to-MFN (privileged); Jump back to OS (reducing privilege) |
|                                                                                      | 5. Return from trap                                                                                                            |                                                                                                                                                                                                |
|                                                                                      |                                                                                                                                | 6. Trap handler: Unprivileged code trying to return from a trap; Return from trap                                                                                                              |
| 7. Resume execution (@PC of instruction); Instruction is retried; Results in TLB hit |                                                                                                                                |                                                                                                                                                                                                |
## Information Gap
Because of transparency, the VMM doesn't know what the guest OS is trying to achieve. There is an __information gap__ between the OS and VMM that can lead to significant inefficiency.

For example, when the OS has no useful work, it will spin in its scheduler loop
```c
while (1)
	; // idle loop
```
Potential solution breaks transparency, in __para-virtualization__ the guest OS has small modifications to operate more effectively in a virtualized environment.
## Container
Also known as OS-level virtualization. Examples include Docker, Solaris Zone, OpenVZ virtual private server, FreeBSD jail

Container vs Native Computer
- A computer program running on an ordinary OS can see all resources
- However, programs running inside a container can only see the container's contents and devices assigned to the container

Container vs Virtual Machine
- They both isolate an application and its dependencies into a self-contained unit that can run anywhere for more efficient and secure use of (shared) resources.
- However, a VM packages up the virtual hardware, a kernel (i.e. OS), and user space for each VM while a container packages up just the user space, which is more efficient but less isolated/secure.
![[virtualmachinevscontainer.png]]
