---
tags:
  - Notes
  - CS3520
---
# Multi-Level Feedback Queue (Chapter 8)
SJF and STCF have good features, but
- they require __oracle__ vision
- they have serious flaws for some workloads

RR has low response time, but it treats all jobs equally which can result in poor turnaround time and frequent context switches. Can we combine all three into a single scheduler?
## Multi-Level Queue
_Rule 1_: If $\text{Priority}(A)>\text{Priority}(B)$, A runs and B doesn't
_Rule 2_: if $\text{Priority}(A)=\text{Priority}(B)$, A and B run in RR order
![[multilevelqueue.png]]

For example:
- Process 1 waits for user to press key, performs a short task such as adding character to the display buffer and then waits for the next key press.
- Process 2 needs several minutes of CPU time to render a video.

Which process is more important? The user wants the video to finish rendering quickly, but also expects "instant" response to keyboard presses. Which processes should get highest priority?
### CPU  Bound vs I/O Bound Processes
Processes that need fast response but little CPU time should be the highest priority. Processes that need long CPU time and little I/O should be lowest priority.
![[multilevelqueuebound.png]]

However, we can't just ask a process whether it's CPU or I/O bound and even if we could, the behavior changes over time. Can we devise policies that account for different types of processes?
### Adding Feedback
_Rule 3_: When a process enters the system, it is placed at the highest priority (topmost queue)
_Rule 4a_: If a process uses up an entire time slice while running, its priority is reduced (i.e. it moves down one queue)
_Rule 4b_: If a process gives up the CPU before the time slice is up, it stays at the same priority level
![[multilevelqueuefeedback.png]]
## Examples
### MLFQ with One Job
A long job arrives at time 0
![[mlfqex1.png]]
### MLFQ with Two Jobs
A medium job arrives at time 100, it starts in Q2 giving it priority
![[mlfqex2.png]]
### MLFQ with Frequent I/O Bound Processes
Several short jobs arrive and are completed quickly while a long job keeps making progress.
We are getting the same result as STCF, but without needing an oracle!
![[mlfqex3.png]]
## Problems
### Starvation
What happens if we turn up the rate of I/O bound jobs? Now the long job can't make any progress and faces __starvation__.
![[mlfqstarvation.png]]

We can add a new rule to avoid this (priority boost)
_Rule 5_: After some time period $S$, move all the processes in the system to the topmost queue
![[mlfqpriorityboost.png]]
### Gaming the System
Smart programmers will catch on and say "I can make my process run faster if I never let a complete quanta expire".
![[mlfqgaming.png]]

Thus, we need to change our rule 4.
New _Rule 4_: Once a process uses up its time allotment at a given level (regardless of how many times it's given up the CPU), its priority is reduced (i.e. it moves down one queue)
![[mlfqnewrule4.png]]
## Optimization: Lower Priority, Longer Quanta
Longer quanta in the lower queues can reduce frequency of context switches.
![[mlfwlowerprioritylongerquanta.png]]
## The Complete MLFQ
_Rule 1_: If $\text{Priority}(A)>\text{Priority}(B)$, A runs and B doesn't
_Rule 2_: if $\text{Priority}(A)=\text{Priority}(B)$, A and B run in RR order
_Rule 3_: When a process enters the system, it is placed at the highest priority (topmost queue)
_Rule 4_: Once a process uses up its time allotment at a given level (regardless of how many times it's given up the CPU), its priority is reduced (i.e. it moves down one queue)
_Rule 5_: After some time period $S$, move all the processes in the system to the topmost queue