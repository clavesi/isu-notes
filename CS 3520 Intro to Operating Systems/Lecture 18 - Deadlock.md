---
tags:
  - Notes
  - CS3520
---
# Deadlock (Chapter 32)
Suppose threads A and B both require exclusive access to two files, each protected by a mutex lock. If thread A locks file1 and thread B locks file2, neither can proceed, they are deadlocked.
```cpp
// Thread A
pthread_mutex_lock(&file1_mutex);
pthread_mutex_lock(&file2_mutex);

// DEADLOCK

// add a reference to file 1 about 2
add_reference(file1, file2);

pthread_mutex_unlock(&file1_mutex);
pthread_mutex_unlock(&file2_mutex);
```

```cpp
// Thread B
pthread_mutex_lock(&file2_mutex);
pthread_mutex_lock(&file1_mutex);

// DEADLOCK

// add a reference to file 2 about 1
add_reference(file1, file2);

pthread_mutex_unlock(&file2_mutex);
pthread_mutex_unlock(&file1_mutex);
```
Here, it goes
1. Thread A gets lock on file 1
2. Thread B gets lock on file 2
3. Thread A waits for lock on file 2
4. Thread B waits for lock on file 1
5. DEADLOCK
## Why Do Deadlocks Happen?
Why do deadlocks happen? Why was there deadlock in the previous example?

First observation, there is a __circular wait__ for resources.
![[deadlockcircularwait.png]]

In the code, both threads require __mutual exclusion__ over the resources they need. If it were possible for Thread A and B to be using file 1 at the same time, there would be no deadlock. Remember that mutual exclusion is required to prevent race condition bugs.

Deadlock is possible because both threads in the example _hold_ some resource and then _wait_ for another resource.
```cpp
pthread_mutex_lock(&file1_mutex); // holding a resource
pthread_mutex_lock(&file2_mutex); // now waiting for another resource
add_reference(file1, file2);
pthread_mutex_unlock(&file1_mutex);
pthread_mutex_unlock(&file2_mutex);
```

Recall the concept of _preemption_ when one thread takes the CPU (a resource) from another. We can generalize this to any type of resource. If the OS could just force one of the threads to give up its resource, then a deadlock wouldn't be possible.

Thus, we now have the four conditions for deadlock. _All_ four conditions must hold for a deadlock to be possible:
1. __Mutual exclusion__: threads claim exclusive control of resources that they require (e.g. a thread grabs a lock)
2. __Hold-and-wait__: threads hold resources allocated to them (e.g. locks that they have already acquired) while waiting for additional resources (e.g. locks that they wish to acquire)
3. __No preemption__: resources (e.g. locks) cannot be forcibly removed from threads that are holding them
4. __Circular wait__: there exists a circular chain of threads such that each thread holds one or more resources (e.g. locks) that are being requested by the next thread in the chain
We need to only stop one of these to prevent deadlocks.
## Preventing Circular Wait
One strategy to prevent circular wait is to enforce a __total ordering__ of locks. For example, suppose all threads are required to only lock file 2 after file 1.
```cpp
// Thread A
pthread_mutex_lock(&file1_mutex);
pthread_mutex_lock(&file2_mutex);
add_reference(file1, file2);
pthread_mutex_unlock(&file1_mutex);
pthread_mutex_unlock(&file2_mutex);

// Thread B
pthread_mutex_lock(&file1_mutex); // see how thread B now goes in the same order
pthread_mutex_lock(&file2_mutex);
add_reference(file2, file1);
pthread_mutex_unlock(&file1_mutex);
pthread_mutex_unlock(&file2_mutex);
```
A deadlock is now no longer possible
## Preventing Hold-and-Wait
When possible, it's a good idea to not hold multiple locks at the same time (i.e. don't hold a lock and wait for another). Sometimes it's more efficient to have multiple resources locked at the same time. The example below shows avoiding hold-and-wait by adding an extra buffer.
```cpp
// Perfectly fine to hold a lock as long as the thread 
// doesn't wait for another one while still holding the lock
pthread_mutex_lock(&file2_mutex);
read(file2, buffer);
pthread_mutex_unlock(&file2_mutex);

// Not holding the lock of file2, so it's
// fine to wait for lock on file1
pthread_mutex_lock(&file1_mutex);
read(file1, buffer);
pthread_mutex_unlock(&file1_mutex);
```
## Adding Preemption
What if a thread can have its resource preempted? Then the deadlock would be broken. If not careful, preemption can lead to race condition. One strategy is to restart the thread or process (or in extreme case, reboot the machine). Another alternative is a trylock—try to get the lock but don't block (wait) if it's not available
```cpp
top:
	pthread_mutex_lock(L1);
	if (pthread_mutex_trylock(L2) != 0) {
		pthread_mutex_unlock(L1);
		goto top;
	}
```
## Removing Mutual Exclusion
Another solution would be to remove the need for mutual exclusion.
```cpp
// Atomic instruction: compare and swap
int CompareAndSwap(int* address, int expected, int new) {
	if (*address == expected) {
		*address = new;
		return 1; // success
	}
	return 0;
}

// Example 1: concurrent threads atomically increment
// a value by an amount (remove the need of lock)
void AtomicIncrement(int* value, int amount) {
	do {
		int old = *value;
	} while (CompareAndSwap(value, old, old+amount) == 0);
}

// Example 2: concurrent threads atomically insert to a list
// Solution with lock
int insert(int address) {
	node_t* n = malloc(sizeof(node_t));
	n->value = vaue;
	pthread_mutex_lock(listlock);
	n->next = head;
	head = n;
	pthread_mutex_unlock(listlock);
}

// Solution without lock
int insert(int address) {
	node_t* n = malloc(sizeof(node_t));
	n->value = value;
	do {
		n->next = head;
	} while (CompareAndSwap(&head, n->next, n) == 0);
}
```
## Deadlock Avoidance and Detect and Recover
Preventing deadlocks is a difficult problem, there isn't a good general solution.

Alternatives to preventing deadlocks:
- __Avoid deadlocks__ by modifying the scheduler, a clever scheduler might know that two threads should never be scheduled concurrently because it can result in hold-and-wait.
- __Detect and recover__ from a dead lock—some deadlocks are so difficult to prevent or avoid that OSes use the fallback strategy of detecting the deadlock and rebooting the system when it happens.
## Classic Problem: Dining Philosophers
5 philosophers alternate between thinking and eating. There are 5 chopsticks placed between the philosophers. To eat, a philosopher must pick up two chopsticks (the ones to the right and left of them), to think they put down both chopsticks.
![[fivephilsophers.png]]
```cpp
void *thread_start(void *arg) {
	// ph is the philosopher's id (0 to 4)
	int *ph = (int*)arg;
	while (1) {
		think();
		get_chopsticks(ph);
		eat();
		put_chopsticks(ph);
	}
}
```

A broken solution:
- How to implement `get()` and `put()` functions using semaphores?
- Each chopstick is a type of resources, create a semaphore for each chopstick initialized to 1
- A philosopher must `sem_wait` (decrement) a chopstick semaphore to pick it up and `sem_post` (increment) a chopstick semaphore to put it back
```cpp
sem_t chopsticks[5];

void init_chopsticks() {
	for (int i=0; i<5; i++) {
		sem_init(&chopsticks[i], pshared, 1);
	}
}

void get_chopsticks(int ph) {
	sem_wait(&chopsticks[left(ph)]);
	sem_wait(&chopsticks[right(ph)]);
}

void put_chopsticks(int ph) {
	sem_post(&chopsticks[left(ph)]);
	sem_post(&chopsticks[right(ph)]);
}
```
What's wrong with the solution? Consider the following execution
	Ph0 takes left chopstick
	Context switches to Ph1
	Ph1 takes left chopstick
	Context switches to Ph2
	Ph2 takes left chopstick
	...
	Ph4 takes left chopstick
	Now what? All threads are waiting to take a right chopstick. WE'RE STUCK!
![[fivephilsopherssimplesolutionfailure.png]]
When a group of threads are each waiting on another, forming a cycle, we've formed a deadlock.

One solution to fix this is to consider this simple rule: Ph4 must pick up the right chopstick before the left. 
![[fivephilsopherssimplesolutionsimplefix.png]]
Now, a cycle can't form and thus neither can a deadlock.
```cpp
void get_chopsticks(int ph) {
	if (ph == 4) {
		sem_wait(&chopsticks[right(ph)]);
		sem_wait(&chopsticks[left(ph)]);
	} else {
		sem_wait(&chopsticks[left(ph)]);
		sem_wait(&chopsticks[right(ph)]);
	}
}
```

Now how about this problem, but consider a second chopstick is placed between Ph0 and Ph4. Is a deadlock possible?
```cpp
sem_t chopsticks[5];

void init_chopsticks() {
	sem_init(&chopsticks[0], pshared, 2);
	for (int i=0; i<5; i++) {
		sem_init(&chopsticks[i], pshared, 1);
	}
}
```
![[fivephilsopherstwochopsticks.png]]