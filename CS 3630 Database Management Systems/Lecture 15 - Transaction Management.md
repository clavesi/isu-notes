---
tags:
  - Notes
  - CS3630
---
# Transaction Management
A BMS typically has multiple user programs active simultaneously. These programs read/write the stored data. Reading and writing the same data object may cause conflict.

The simplest solution is to execute programs one by one. Disk accesses are frequent, and relatively slow. We want to keep the CPU working on several user programs concurrently.

How do we handle concurrent program executions? How do we handle machine crashes or a program execution being aborted?

We can use
- Schedules
- Concurrency control
- Multi-granularity locking
## Transaction
A __transaction__ is an execution of a user program. Executing the same program several times generates several transactions. Each transaction has its own execution space, i.e. it is implemented as a process
### Schedule
Given a set of transactions, a __schedule__ is an ordered list of their actions. The order of the actions in each transaction is preserved.
#### Complete
A _complete schedule_ contains either an abort or commit for each transaction in the schedule.
![[completeschedule.png]]
#### Serial
A _serial schedule_ is a schedule that does not interleave the actions of different transactions.
![[serialscheduler.png]]

A serial schedule guarantees __ACID__:
- _Atomicity_: all actions in a transaction are carried out or none are, i.e., committed or aborted
- _Consistency_: each transaction with no concurrent transaction executions must preserve the consistency of the database (has to be enforced by users)
- _Isolation_: transactions are isolated from the effects of other concurrently executing transactions
- _Durability_: once the transaction has been successfully completed, the effects should persist on system crash before all changes are made on disk

Given a set of $n$ transactions, there are $n!$ possible serial schedules and therefore $n!$ different execution results. A schedule is a _serializable schedule_ if its effect on the database is identical to that of some serial schedule.

Now, how do we ensure the order of reads/writes in a given set of transactions forms a serializable schedule?

---
_Example_: Say T1 is transferring $100 from As account to Bs account. T2 is crediting both accounts with a 50% interest payment. So,
$$
\begin{align}
T_{1}: \quad& A=A-100,\quad& B=B+100 \\
T_{2}: \quad& A=1.5A, \quad& B=1.5B
\end{align}
$$
There is no guarantee that T1 will execute before T2 or vice-versa if both are submitted are together. However, the net effect _must_ be equivalent to these two transactions running serially in some order.

If we have $A=100,B=100$. Then after
$$
\begin{align}
T_{1},T_{2}&\Longrightarrow A=0,B=300\\
T_{2},T_{1}&\Longrightarrow A=50,B=250
\end{align}
$$



---
