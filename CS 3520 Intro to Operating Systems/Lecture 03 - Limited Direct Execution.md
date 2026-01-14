---
tags:
  - Notes
  - CS3520
---
# Limited Direct Execution (Chapter 6)
How do we run processes?

We can do it directly, without limits
![[directexecution-nolimit.png]]
But this has a few drawbacks:
- Process has unrestricted access to memory and other resources
- OS has no way to switch to another process and must wait for the program to finish

So, how do we restrict a process' operations? We can use the _processor mode_.
The CPU has a bit that indicates if it's in __user mode__ or __kernel mode__.
- When in user mode, "privileged" instructions are not allowed and memory boundaries are enforced.
	- Cannot read/write outside of address space bounds.
	- Cannot read/write I/O devices
- When in kernel mode, all instructions are allowed.
User processes only execute in user mode, but the OS executes in kernel mode.
![[processormode.png]]

## System Call
A problem arises from this, though: how can a process perform privileged operations, for example reading from a file? There is where a __system call__ comes in.

If we didn't have different modes, user could just make a function call to "kernel" libraries. A __system call__ differs from a normal function call as it transfers control to the OS.

A user process initiates a system call by causing a __trap__ (a software generated interrupt)
- e.g., the RISC V instruction that causes a trap is __ecall__

![[systemcall.png]]
![[systemcalldetails.png]]

> [!info] Process Control Block (struct proc) in xv6
> To accomplish this, we use `uint64 kstack` in proc.h
> ```c
> // ...
>
>struct proc {
>	// ...
>	uint64 kstack;               // Virtual address of kernel stack
>	// ...
>};
>```

Traps are handled using a _trap table_
![[traptable.png]]

An _example_ system call
Library functions like `printf` typically have some code that executes in user mode and then makes one or more system calls.
![[systemcallexample.png]]
## Switch Between Processes
### Cooperative Approach: Wait for System Calls
A well-behaving process makes a __yield__ system call after it has executed for awhile. A process initializes an I/O operation by making a system call (e.g. read, write). Once a trap to the OS happens, the scheduler can switch processes.
### Non-Cooperative Approach: Timer Interrupt
![[timerinterrupt.png]]
![[timerinterruptoscontrol.png]]

> [!info] Process Control Block (struct proc) in xv6
> To handle switching processes, we use the `struct context` in proc.h
> ```c
>// Saved registers for kernel context switches
>struct context {
>	uint64 ra;
>	uint54 sp;
>
>	// callee-saved
>	uint64 s0;
>	uint64 s1;
>	uint64 s2;
>	uint64 s3;
>	uint64 s4;
>	uint64 s5;
>	uint64 s6;
>	uint64 s7;
>	uint64 s8;
>	uint64 s9;
>	uint64 s10;
>	uint64 s11;
> };
>
> // ...
>
>struct proc {
>	// ...
>	uint64 kstack;               // Virtual address of kernel stack
>	// ...
>	struct context context;      // switch() here to run process
>	//...
>};
>```

> [!info] switch.s
>```s
># Context switch
>#
>#     void switch(struct context* old, struct context* new);
>#
># Save current registers in old. Load from new.
>
>.globl switch
>switch:
>	# store registers to old context (sd = store doubleword)
>	sd ra, 0(a0)
>	sd sp, 8(a0)
>	sd s0, 16(a0);
>	sd s1, 24(a0);
>	sd s2, 32(a0);
>	# repeat up to s11
>
>	# load new context to registers (ld = load doubleword)
> 	ld ra, 0(a1)
>	ld sp, 8(a1)
>	ld s0, 16(a1)
>	ld s1, 24(a1)
>	ld s2, 32(a1)
>	# repeat up to s11
>
> 	ret
>```
## Limited Direct Execution Summary
_Time-sharing_ is the idea that multiple processes can run together on a single machine as though they are in sole control of the machine.

How do processes share time?
- _Multiprogramming_—when a process waits for I/O, the OS can have another take over the CPU
- _Multitasking_—each process gets a time-slice, a time limit before the  next process gets to execute on the CPU

How does the OS keep control?
- Hardware provides _interrupts_, _kernel mode_, and _user mode_.
- System calls(cooperative) and interrupts (non-cooperative) enable OS to regain control after starting a process