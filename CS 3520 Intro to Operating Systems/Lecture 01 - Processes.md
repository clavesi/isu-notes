---
tags:
  - Notes
  - CS3520
---
# Processes (Chapter 4)
## Program vs Process
A __program__ is instructions (including static data) stored on disk—an executable file

A **process** is a running program

Process Creation
![[processcreation.png]]

The __address space__ is where the program's data resides
![[addressspace.png]]

The **Process Control Block (PCB)** is a structure the OS uses to keep track of the process information
![[processcontrolblock.png]]
## Process Information
A process is more than a list of instructions, execution requires knowing
- Which instruction to execute next? _Program Counter_
- What is the immediate data on which instructions operate? _Registers_
- Where are the instructions and data stored in memory? _Address Space_
- How to find parameters of current function? _Stack and frame pointer_
- And more that we will cover later in this class (e.g. open files, thread, ...)

> [!info] Process Control Block (struct proc) in xv6
> proc.h — This is a file we will add on to as we learn more about how everything works.
> ```c
> // Saved registers for kernel context switches
> struct context {
> 	uint64 ra;
> 	uint54 sp;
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
>enum procstate { UNUSED, USED, SLEEPING, RUNNABLE, RUNNING, ZOMBIE };
>
>// Per-process state
>struct proc {
>	struct spinlock lock;
>
>	// p->lock must be held when using these:
>	enum procstate state;        // Process state
>	void *chan;                  // If non-zero, sleeping on channel
>	int killed;                  // If non-zero, have been killed
>	int xstate;                  // Exit status to be returned to parent's wait
>	int pid;                     // Process ID
>
>	// proc_tree_lock must be held when using this:
>	struct proc *parent;         // Parent process
>
>	// these are private to the process, so p->lock need not be held
>	uint64 kstack;               // Virtual address of kernel stack
>	uint64 sz;                   // Size of process memory (bytes)
>	pagetable_t pagetable;       // User page table
>	struct trapframe *trapframe; // Data page for tampoline.S
>	struct context context;      // swtch() here to run process
>	struct file *ofile[NOFILE];  // Open files
>	struct inode *cwd;           // Current directory
>	char name[16];               // Process name (debugging)
>};
>```

Process In Execution
![[processinexecution.png]]
During execution, that state of the CPU core is dedicated to the process.

Multiple Processes
![[multipleprocesses.png]]

Scheduler: Running and Ready
![[schedulerrunningandready.png]]
The __scheduler__ is part of the OS and manages the process' __states__. Only one process __running__ at a time (for each CPU core). Other processes that are ready to execute go in a __ready queue__. When the running process completes, a ready process is scheduled to run next.

When there are multiple processes, should we run them one by one sequentially?
## Multiprogramming
Processed need to perform I/O, e.g., disk read/write

Consider a process that makes a random read from disk
	Hard disk drive  latency 10ms and SSD latency 1ms
	CPU clock 0.3ns cycle and 1 instruction per cycle
	10 million instructions wasted waiting for SSD and 100 million for HDD.
Cleary, this is not a good use of the CPU.

__Multiprogramming__ is letting the user run multiple processes together. When one process needs to wait for I/O, another can be scheduled on the CPU.

Scheduler with blocked state
![[schedulerwithblockedstate.png]]
When a process is waiting for I/O, it is placed in the __blocked__ queue (in blocked state). Next process in ready queue is set to running. When a blocked process finishes I/O, it returns to the ready state.

Context Switch
![[contextswitch.png]]
Save CPU context of descheduled process (so the process _can resume from this pointer_ later). Load CPU context of scheduled process

Example: Multiprogramming with two processes

| Time | Process0    | Process1  | Notes                                 |
| ---- | ----------- | --------- | ------------------------------------- |
| 1    | _Running_   | Ready     |                                       |
| 2    | _Running_   | Ready     |                                       |
| 3    | _Running_   | Ready     | Process0 initiates I/O                |
| 4    | __Blocked__ | _Running_ | Process0 is blocked, so Process1 runs |
| 5    | __Blocked__ | _Running_ |                                       |
| 6    | Ready       | _Running_ | I/O done                              |
| 7    | Ready       | _Running_ | Process1 now done                     |
| 8    | _Running_   |           |                                       |
| 9    | _Running_   |           |                                       |
## Recap
Process data structures:
- User space
- PCB (process control block)
Scheduler
- Sequential execution vs multiprogramming
- Process states/queues
- Context switch