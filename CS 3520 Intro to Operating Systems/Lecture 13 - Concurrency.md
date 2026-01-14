---
tags:
  - Notes
  - CS3520
---
# Concurrency (Chapter 26)
We have explored how OSes use concurrency
- Multiprogramming—to utilize the CPU efficiently when programs block for I/O
- Multitasking—to give all programs a fair slice of the CPU and make progress

What about providing concurrency within a process?
- Programs have tasks that need to block for I/O
- Programs want to be responsive to the user while performing tasks in the background
- Programs want to distribute their computations across multiple CPUs to complete faster

Processes can have multiple __threads__—concurrent points of execution. Threads are multiple points of execution of a program within a single process. Multiple points of execution means each thread must have its own program counter (PC - next instruction to execute) and call stack.

Each thread has its own stack segment. Program, data, and heap are shared with the process.
![[concurrencythreads.png]]

Recall the Process Control Block (PCB)
- Keeps track of information for each process
- Stores execution context to enable context switching out of and back into the process
Thread Control Block (TCB) is similar, but
- threads share process code, data, and heap segments
The scheduler uses both PCBs and TCBs to decide which thread to run next.
![[pcbandtcb.png]]

__Concurrent__ means multiple threads making progress in time but may be implemented by time-sharing. It can be on one or more CPU cores.
__Parallel__ means multiple thread instructions executing independently on multiple CPU cores.
Concurrency of threads enables
- I/O Overlap—can overlap blocking I/O with other program tasks (same concept as multiprogramming)
- Responsiveness—user can continue to interact with system even when program is performing heavy processing in the background
Parallelism of threads enables
- Performance—finish more tasks in less time by distributing load to multiple CPU cores
![[concurrencyvsparallelism.png]]

Are threads needed? What about multiple processes? For example, xv6 does not have user threads. Instead, use `fork()`, `pipe()`, and `wait()` to manage concurrent processes.
Threads provide more convenience and better performance.
- Simple memory sharing (all threads share same data and heap)
- Lower cost of thread creation (don't need to allocate new address space, just stack)
- Lower cost of context switch (only change stack and registers)
## Problem?
```c
include <stdio.h>
#include <pthread.h>

static volatile int counter = 0;

void *mythread(void *arg) {
	printf("thread %s: begin\n", (char *) arg);
	for (int i = 0; i < 1e7; i++) {
		counter++;
	}
	printf("thread %s: end\n", (char *) arg);
	return NULL;
}

int main() {
	pthread_t p1, p2;
	printf("main: begin\n");
	
	pthread_create(&p1, NULL, mythread, "A");
	pthread_create(&p2, NULL, mythread, "B");
	
	pthread_join(p1, NULL);
	pthread_join(p2, NULL);
	
	printf("main: done with both (counter = %d)\n", counter);
	return 0;
}
```

Here, a problem arises. The scheduler can decide to context switch to another thread at any instruction
```
HIGH LEVEL CODE                     ASSEMBLY
----------------                    ----------------
	                                mov 0x8049a1c, %eax    <-- can switch here
counter = counter + 1;              add $0x1, %eax         <-- or here
                                    mov %eax, 0x8049a1c    <-- or here
```

Concurrent update of shared memory can result in a __race condition__ bug.
![[racecondition.png]]