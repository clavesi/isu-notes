---
tags:
  - Notes
  - CS3520
---
# Locks (Chapter 28)
__Mutual Exclusion__—prevent multiple threads from entering a [[Lecture 14 - Thread API#^302609|critical section]]
__Fairness__—each thread contending for lock get fair opportunity to enter; do not _starve_ a thread by always giving priority to others
__Performance__—time overhead of entering and exiting critical section
## Simple Hardware Solution - Disable Interrupts
The simple solution is to disable interrupts
```c
void lock() {
	DisableInterrupts();
}
void unlock() {
	EnableInterrupts();
}
```
But this has many negative aspects:
- Enable and disable interrupts are privileged instructions
- OS loses control—user program can keep CPU for as long as it wants
- Can result in important interrupts getting delayed or lost
## Simple Software Solution
```c
typedef struct __lock_t { int flag; } lock_t;

void init(lock_t *mutex) {
	// 0 -> lock is available, 1 -> held
	mutex->flag = 0;
}
void lock(lock_t *mutex) {
	while (mutex->flag == 1) // TEST the flag
		; // spin-wait (do nothing)
	mutex->flag = 1; // now SET it
}
void unlock(lock_t *mutex) {
	mutex->flag = 0;
}
```

However, this has a race condition!

| Thread 1                            | Thread 2                       |
| ----------------------------------- | ------------------------------ |
| call `lock()`                       |                                |
| `while (flag == 1)`                 |                                |
| interrupt: switch to thread 2       |                                |
|                                     | call `lock()`                  |
|                                     | `while (flag == 1)`            |
|                                     | `flag = 1;`                    |
|                                     | intrerrupt: switch to thread 1 |
| `flag = 1; // set flag to 1 (too!)` |                                |
## Peterson's Algorithm
```c
int flag[2];
int turn;

void init() {
	// indicate you intend to hold the lock flag w/ 'flag'
	flag[0] = flag[1] = 0;
	// whose turn is it? (thread 0 or 1)
	mutex->flag = 0;
}
void lock() {
	// 'self' is the thread ID of caller
	flag[self] = 1;
	// make it other thread's turn
	turn = 1 - self;
	while ((flag[1-self] == 1) && (turn == 1 -self))
		; // spin-wait while it's not your turn
}
void unlock() {
	// simply undo your intent
	flag[self] = 0;
}
```
This can be extended to more than 2 processes!

Case 1: Sequential execution
For example, `Proc0.lock(); Proc1.lock()`.
`Proc0` finds `flag[1] == 0`, so it locks.
`Proc1` can lock only after `Proc0` unlocks.

Case 2: Concurrent execution

| time | P0            | P1            |
| ---- | ------------- | ------------- |
| t    | `flag[0] = 1` | `flag[1] = 1` |
| t+1  | `turn = 1`    |               |
| t+2  | (block)       | `turn = 0`    |
| t+3  | lock!         | (block)       |
| t+4  | unlock        | (block)       |
| t+5  |               | lock!         |
There are some disadvantages to this, though
- Does not work on modern computer architectures
- To improve performance, processors can reorder instructions that have no dependencies
- What happens if assignments to `flag` and `turn` are reordered?
## Hardware Support - Test-and-Set
Common hardware support is a test-and-set instruction
```c
int TestAndSet(int* old_ptr, int new) {
	int old = *old_ptr;  // fetch old value at old_ptr
	*old_ptr = new;      // store new into old_ptr
	return old;          // return the old value
}
```
Operation of test-and-set is as above, but the important point is that it's not software, it is an __atomic instruction__ (can't be interrupted), so therefore no race condition is possible

How to use this to build a lock?
```c
typedef struct __lock_t { 
	int flag; 
} lock_t;

void init(lock_t *lock) {
	// 0: lock is available, 1: lock is held
	lock->flag = 0;
}

void lock(lock_t *lock) {
	while (TestAndSet(&lock->flag, 1) == 1)
		; // spin-wait
}

void unlock(lock_t *lock) {
	lock->flag = 0;
}
```
## Problems
All the approaches we've seen are __spin locks__, a waiting thread that keeps checking until the lock is available. This uses CPU for an indefinite amount of time—single CPU, wait for time slice to expire and on threaded means $N$ threads contending for lock wait $N-1$ time slices. 

The solution to this is fairness—when multiple threads are contending for lock the winner is up to chance, it's just the one who executes `TestAndSet` first.

A more controlled mechanism is a FIFO queue for threading waiting on lock. `park()` is a system call to put thread to sleep until `unpark(tid)` is called.
```c
typedef struct __lock_t { 
	int flag; 
	int guard;
	queue_t *q;
} lock_t;

void lock_init(lock_t *m) {
	m->flag = 0;
	m->guard = 0;
	queue_init(m->q);
}

void lock(lock_t *m) {
	while (TestAndSet(&m->flag, 1) == 1)
		; // accquire guard lock by spinning
	if (m->flag == 0) {
		m->flag = 1; // lock is accquired
		m->guard = 0;
	} else {
		queue_add(m->q, gettid());
		m->guard = 0;
		park();
	}
}

void unlock(lock_t *m) {
	while (TestAndSet(&m->flag, 1) == 1)
		; // accquire guard lock by spinning
	if (queue_empty(m->q))
		m->flag = 0; // let go of lock; no one wants it
	else
		unpark(queue_remove(m->q)) // hold lock for nexxt thread
	m->guard = 0;
}
```