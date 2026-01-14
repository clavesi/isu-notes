---
tags:
  - Notes
  - CS3520
---
# Fair Scheduling (CFS)
## Recap
MLFQ scheduling - Scheduling based on Multi-level Feedback Queues

Lottery Scheduling - Random, non-deterministic, long-run fairness

Stride-Scheduling - Deterministic, long-run and short-term fairness

Linux CFS (Completely Fair Scheduler) - Track runtime for process; pick the shortest-runtime to run
## CFS
Procedure:
- For each process, the OS keeps track of its runtime (i.e. how much time it has run on CPU)
- Every certain time interval, the scheduler picks the runnable process with the lowest runtime

How do we determine the interval? It can't be too long or too short.

We have two parameters: `sched_latency` and `min_granularity`

For example, `sched_latency` = 48 ms. (Ideally, the time period for scheduling "all" runnable processes once.)

`sched_latency` is divided into $n$ slices, where $n$ is typically the number of running/runnable processes.
- For example, if $n=4$, each slice = 12 ms

The slice can't be too shirt: slice >= `min_granularity`, where `min_granularity` is another parameter.
- For example, if $n=10$ and `min_granularity` = 6 ms, each slice = 6 ms

For each slice, CFS picks the runnable process with the smallest runtime to run

> [!example]
> Let `sched-latency` = 48ms, `min_granularity` = 24ms, $n=4$ ==> each slice = 24ms
>
>| Scheduling Time | Process A Runtime | Process B Runtime | Process C Runtime | Who Runs? |
| --------------- | ----------------- | ----------------- | ----------------- | --------- |
| 0               | 0                 | 0                 | 0                 | A         |
| 24              | 24                | 0                 | 0                 | B         |
| 48              | 24                | 24                | 0                 | C         |
| 72              | 24                | 24                | 24                | A         |
| 96              | 48                | 24                | 24                | B         |
| 120             | 48                | 48                | 24                | C         |
| 144             | 48                | 48                | 48                | ...       |
### Different Priorities
What if processes are of different priorities?

Each process is assigned a "nice" value, an integer between -20 and +19. The nice value is mapped to weight
```c
static const int nice_to_weight[40] = {
	/*-20*/ 88761, 71755, 56483, 46273, 36291,
	/*-15*/ 29154, 23254, 18705, 14949, 11916,
	/*-10*/ 9548,  7620,  6100,  4904,  3906,
	/* -5*/ 3121,  2501,  1991,  1586,  1277,
	/* 0*/  1024,  820,   655,   526,   423,
	/* 10*/ 110,   87,    70,    56,    45,
	/* 15*/ 36,    29,    23,    18,    15,
};
```
A larger nice means a smaller weight (lower priority)
### Dynamic `time_slice` and Runtime
Instead of assigning the same-length slice for each process. For each process $k$:
$$\text{time\_slice}=\text{sched\_latency} \cdot \frac{\text{weight}_{k}}{\text{weight}_{0}+\text{weight}_{1}+\dots+\text{weight}_{{n-1}}}$$
A process with a larger weight gets longer  $\text{time\_slice}$ per $\text{sched\_latency}$!

Instead of counting the physical (actual) runtime for each process, we count virtual runtime, such that for process $k$
$$\text{vruntime}_{k}=\text{vruntime}_{k}+\text{runtime}\cdot \frac{\text{weight}_{0}}{\text{weight}_{k}}$$
A process with larger weight has short `vruntime` counted per `shed_latency`, though the physical runtime is longer!

With the mechanisms of dynamic `time_slice` and dynamic `vruntime`, processes with higher priority (i.e. lower nice value and larger weight) gain more advantage—they are allocated with more CPU time!
### Efficient Sorting of Processes
At each scheduling time, the runnable process with the shortest `vruntime` should be picked
- CFS uses red-black tree (self-balancing binary search tree) to quickly find process with lowest `vruntime`
![[cfssortingredblack.png]]

What if a new process joins?
CFS is stateful, not stateless! Thus, `vruntime` is tracked for each process.
Newer process will gain advantage? To address this issue, the `vruntime` of a new process is set to the shortest one of the existing runnable processes.
