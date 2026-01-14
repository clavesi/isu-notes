---
tags:
  - Notes
  - CS3520
---
# Semaphores (Chapter 31)
We've seen examples of how locks and condition variables are used together. While working on a new OS in the 1960s, Edsger Dijkstra saw these usage patterns and created the __semaphore__—a variable that provides locking and signaling.

Semaphores restrict how many threads have access to a resource at any time, by keeping a count of the resources available.
```c
#include <semaphore.h>

sem_t s;
// Must always initialize a semaphore with the number
// of resources available
sem_init(&s, pshared, 5); // 5 resources available

/* decrease the value of s by 1
 * if s < 0, wawit (sleep) until woken up
 */
sem_wait(&s); // try to get a resource. if none available, wait until one is

/* increment the value of s by 1
 * if there is one or more threads waiting, wake on
 */
sem_post(&s); // give up resource, signal one resource is available
```

To use a semaphore like a mutex lock
- Initialize `s` to 1
- Acquire lock with `sem_wait(&s)`
- Release lock with `sem_post(&s)`
Only one thread will be allowed into critical section. Because semaphore can be interpreted as being in one of two states—locked or unlocked—this usage is called a _binary semaphore_.

To use a semaphore to signal. Sometimes it's useful to initialize a semaphore to 1. For example, one threads waits for another to send a signal.
```c
sem_t s;

void* child(void* arg) {
	printf("child\n");
	sem_pos(&s);
	return NULL;
}

int main() {
	sem_init(&s, 0, 0);
	printf("parent: being");
	pthread_t c;
	pthread_create(&c, NULL, child, NULL);
	sem_wait(&s);
	printf("parent: end\n");
	return 0;
}
```
## Problems
### Producer/Consumer (Bounded Buffer) Problem With Semaphores
```c
sem_t mutex, empty, full;
sem_init(&mutex, 0, 1); sem_init(&empty, 0, 1); sem_init(&full, 0, 0);
void* producer(void* arg) {
	int i;
	for (i = 0; i < loops; i++) {
		// Empty represents the number of empty buffer "spaces".
		// When 0, the producer must wait for a space to empty out
		sem_wait(&empty);sem_wait(&mutex);
		put(i);
		sem_post(&mutex);sem_post(&full); // filled one space
	}
}
void* consumer(void* arg) {
	int i;
	for (i = 0; i < loops; i++) {
		// Fulll represents the number of filled buffer "spaces".
		// When 0, the consumer must wait for a space to fill up
		sem_wait(&full);sem_wait(&mutex);
		putint tmp = get();
		sem_post(&mutex);sem_post(&empty); // emptied one space
		printf("%d\n", tmp);
	}
}
```
### Readers-Writers Problem
A data set is shared among multiple threads
- Readers—only read the data set
- Writers—can both read and write
Solution must satisfy the following:
1. Only one writer can perform writing at any time
2. Reading is not allowed while a writer is writing
3. Many readers can perform reading concurrently

Shared variables:
- Semaphore `rw_mutex` initialized to 1 (used as lock)
	- Used by both readers and writers to ensure that the shared file is
		- either exclusively accessed by a writer
		- or accessed by only reader(s)
- Integer `read_count` counts the number of readers that are currently reading, initialized to 0
- Semaphore `mutex` initialize to 1 (used as lock)
	- Used by readers to ensure mutual exclusion when `read_count` is updated
```c
// The structure of a writer process
while (true) {
	sem_wait(&rw_mutex);

	// * ...
	// * writing is performed
	// * ...

	sem_post(&rw_mutex);
}

// The structure of a reader process
while(true) {
	sem_wait(&mutex);
	read_count++;
	if (read_count == 1)
		// First reader in grabs rw_mutex
		sem_wait(&rw_mutex);
	sem_post(&mutex);
	
	// * ...
	// * reading is performed
	// * ...

	sem_wait(&mutex);
	read_count--;
	if (read_count == 0)
		// Last reader out releases rw_mutex
		sem_post(&rw_mutex);
	sem_post(&mutex);
}
```