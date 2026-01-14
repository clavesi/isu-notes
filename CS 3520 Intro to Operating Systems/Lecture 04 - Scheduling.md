---
tags:
  - Notes
  - CS3520
---
# Scheduling (Chapter 7)
The __workload__ of a system consists of many processes with often different and conflicting requirements and user expectations
- Some processes just want a lot of CPU time (CPU bound)
- Others require a quick response to I/O (I/O bound)
- Users expect applications to be responsive (interactive)

What scheduling policies will best meet user expectations?
## Jobs
Real processes alternate between needing CPU time and waiting for I/O. We call the time when a process needs CPU time, a _job_ or _CPU burst_. The time when a process needs to wait is an _I/O burst_.
An OS that only has a single process might look like
![[jobsingleprocess.png]]
## Time-Sharing
A scheduler may not let a process complete its job in one run on the CPU. On time-sharing systems, the scheduler may _preempt_ a process, swapping it with a different process before it has completed its job.

_Example_: Process A has a CPU burst of 150ms and Process B has a CPU burst of 100ms.
![[jobtimesharing.png]]
There are a few metrics we use to measure this.
- $T_{\text{arrival}}$—time when job first enters ready state
- $T_{\text{completion}}$—time when job finishes
- $T_{\text{firstrun}}$—time when job starts its first run on the CPU
Supposing both A and B arrive at time 0, then
- A: $T_{\text{firstrun}}=0, T_{\text{completionA}}=250$
- B: $T_{\text{firstrun}}=50, T_{\text{completionA}}=200$

The time to complete a job—the turnaround time
$T_{\text{turnaround}}=T_{\text{completion}}-T_{\text{arrival}}$
- A: $T_{\text{turnaroundA}}=250-0=250$
- B: $T_{\text{turnaroundB}}=200-0=200$

The time to first execution on CPU—the response time
$T_{\text{response}}=T_{\text{firstrun}}-T_{\text{arrival}}$
- A: $T_{\text{responseA}}=0-0=0$
- B: $T_{\text{responseB}}=50-0=50$

Why have different these metrics?
- Turnaround time tells time to complete jobs, which is good for CPU bound processes, where getting enough CPU runtime is the main concern.
- Response time tells how long to respond to I/O, which is good for I/O bound (interactive) processes, which have short CPU bursts and frequent I/O
- There are other metrics, one which we look at later is __fairness__
## Policies
### FIFO
Implementation: FIFO queue
Preemption: None
Advantage: Easy to implement

_Example_: Jobs arrive in the order of A, B, C
![[jobsfifo1.png]]

_Example_: Jobs arrive in the order C, A, and B
![[jobsfifo2.png]]

Performance depends on the arrival order. Large upfront CPU burst can hurt turnaround and response time.
### Shortest Job First (SJF)
Implementation: Priority queue sorted by job length (shortest first)
Preemption: None
Advantage: Optimal average turnaround time when all jobs arrive at the same time

_Example_: Jobs arrive in the order A, B, and C
![[jobssjf1.png]]

_Example_: What happens if short jobs arrive after we've started a long job? We're back to high turnaround and response times.
![[jobssjf2.png]]
### Shortest Time-to-Completion First (STCF)
Implementation: Priority queue sorted by time to completion (shortest first)
Preemption: If new job arrives with a shorter time to completion, it preempts
Advantage: Short jobs don't need to wait for long jobs to complete

_Example_: Jobs arrive in the order A, B, and C
![[jobsstcf1.png]]

_Example_: Jobs arrive the order A, B, and C
![[jobsstcf2.png]]
### Round Robin (RR)
Implementation: FIFO queue
Preemption: Job on CPU gets _time-slice_, preempt when time expired
Advantage: Low response time

_Example_: Jobs arrive in the order A, B, and C; time-slice is 25
![[jobsrr1.png]]

RR has great response time with guaranteed upper bound. 
	(worst_case_response_time = time_slice * (num_jobs - 1)
It has a bad average turnaround time and frequent context switches reduce CPU efficiency.

_Example_: Jobs arrive in the order A, B, and C; time-slice is 25
![[jobsrr2.png]]
### Another Problem with SJF and STCF: Oracle
Scheduler doesn't know how long it will take for a job to complete. SJF and STCF require an __oracle__, aka the ability to see into the future. How can we get the benefits of STCF in a real system?