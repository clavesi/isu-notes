---
tags:
  - Notes
  - CS3520
---
# Condition Variable (Chapter 30)
We have seen __spinning loops__ are very inefficient. It is a common need for a thread to wait for another thread to complete some task, for example, `pthread_join()`. How do we provide an efficient wait?

PROBLEM:
```c
void* child(void* arg) {
	printf("child\n");
	// XXX how to indicate we are done?
	return NULL;
}

int main(int argc, int* argv[]) {
	printf("parent: begin\n");
	pthread_t c;
	pthread_create(&c, NULL, child, NULL); // create child
	// XXX how to wait for child?
	printf("parent: end\n");
	return 0;
}
```

A simple solution—spinning loop:
```c
volatile int done = 0;

void* child(void* arg) {
	printf("child\n");
	done = 1;
	return NULL;
}
int main(int argc, int* argv[]) {
	printf("parent: begin\n");
	pthread_t c;
	pthread_create(&c, NULL, child, NULL); // create child
	while (done == 0)
		; // spin
	printf("parent: end\n");
	return 0;
}
```

A __condition variable__ is a queue that threads can put themselves in when _waiting_ from some _condition_. Some other thread can wake one (or more) of the waiting threads by __signaling__ the condition.
For example, `pthread`
```c
pthread_cond_signal(pthread_cont_t* c);
pthread_cond_wait(pthread_cont_t* c, pthread_mutex_t* mutex);

int done = 0;
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER:
pthread_cond_t c = PTHREAD_COND_INITIALIZER;

void thr_exit() {
	pthread_mutex_lock(&m);
	done = 1;
	pthread_cond_signal(&c);
	pthread_mutex_unlock(&m);
}

void* child(void* arg) {
	printf("child\n");
	thr_exit();
	return NULL;
}

void thr_join() {
	pthread_mutex_lock(&m);
	while (done == 0)
		pthread_cond_wait(&c, &m);
	pthread_mutex_unlock(&m);
}

int main(int argc, char* argv[]) {
	printf("parent: begin\n");
	pthread_t p;
	pthread_create(&p, NULL, child, NULL);
	thr_join();
	printf("parent: end\n");
	return 0;
}
```

Note the correct usage—`pthread_cond_wait` gives up lock when thread goes to blocked state and requires it before return (in `thr_join()`).

Why put Signal and Wait in Critical Section? What if we did
```c
void thr_exit() {
	done = 1;
	pthread_cond_signal(&c);
}
void thr_join() {
	if (done == 0)
		pthread_cond_wait(&c);
}
```
Well, consider:
- T1 line 7 — it has done=0, so it takes the true branch
- Context switch to T2
- T2 line 2
- T2 line 3 — calls signal before the other thread is waiting
- Context switch to T1
- T1 line 8 — now T1 is stuck in wait
## Classic Concurrency Problems
Concurrency makes reasoning about code very difficult. There are several classic example problems that have been created to illustrate issues in concurrency and common solutions. It is a good idea to study the solutions to these problems and use them as pattern in your own code.
### The Producer/Consumer (Bounded Buffer) Problem
One or more producer threads generate data items and place in a buffer.
One or more consumers grab items from the buffer and consume them
Common example: a pipe between processes acts as a buffer with concurrent producer and consumer.

A non-thread-safe version
```c
void* producer(void* arg) {
	int i;
	int loops = (int)arg;
	for (i = 0; i < loops; i++) {
		put(i);
	}
}
void* consumer(void* arg) {
	while(1) {
		int tmp = get();
		printf("%d\n", tmp);
	}
}
```
Note the `put()` and `get()` function are as follows
```c
int buffer;
int count = 0; // initially empty

void put(int value) {
	assert(count == 0);
	count = 1;
	buffer = value;
}
int get() {
	assert(count == 1);
	count = 0;
	return buffer;
}
```
#### Attempt 1 (Broken)
Need some way to prevent calling `put` of full buffer and `get` on empty buffer.
```c
int loops; // must initialize somewhere...
cond_t cond;
mutex_t mutex;

void* producer(void* arg) {
	int i;
	for (i = 0; i < loops; i++) {
		pthread_mutex_lock(&mutex);
		if (count == 1)
			pthread_cond_wait(&cond, &mutex);
		put(i);
		pthread_cond_signal(&cond);
		pthread_mutex_unlock(&mutex);
	}
}
void* consumer(void* arg) {
	int i;
	for (i = 0; i < loops; i++) {
		pthread_mutex_lock(&mutex);
		if (count == 0)
			pthread_cond_wait(&cond, &mutex);
		int tmp = get();
		pthread_cond_signal(&cond);
		pthread_mutex_unlock(&mutex);
		printf("%d\n", tmp);
	}
}
```

This attempt is broken. To understand why, we need to know one more detail about condition variables:

The most common implementations of condition variables (including `pthread`) follow __mesa semantics__. When a sleeping (waiting) thread is woken, it is placed in a ready queue. It does not require the mutex lock to be in the queue. Only when it's its turn to run does it acquire the lock.

This can lead to issues
Consider 2 consumers and 1 producer
- Consumer1 waits for condition
- Producer signals which puts Consumer1 in ready queue
- Before Consumer1 runs, Consumer2 consumes buffer
- Consumer1 is set to running and tries to consume from empty buffer (error!!!)
#### Attempt 2 (Better, but still broken)
Consider 2 consumers and 1 producer, what can go wrong?
```c
int loops; // must initialize somewhere...
cond_t cond;
mutex_t mutex;

void* producer(void* arg) {
	int i;
	for (i = 0; i < loops; i++) {
		pthread_mutex_lock(&mutex);
		while (count == 1)
			pthread_cond_wait(&cond, &mutex);
		put(i);
		pthread_cond_signal(&cond);
		pthread_mutex_unlock(&mutex);
	}
}
void* consumer(void* arg) {
	int i;
	for (i = 0; i < loops; i++) {
		pthread_mutex_lock(&mutex);
		while (count == 0)
			pthread_cond_wait(&cond, &mutex);
		int tmp = get();
		pthread_cond_signal(&cond);
		pthread_mutex_unlock(&mutex);
		printf("%d\n", tmp);
	}
}
```

Consider 2 consumers and 1 producer
- Consumer1 and Consumer2 both go into wait.
- Producer adds to buffer and waits.
- Consumer1 consumes from buffer and signals.
- Consumer 2 gets the signal, it tries to read from empty buffer.
#### Working Version
Need condition variables to signal empty and full, respectively.
```c
cond_t empty, fill;
mutex_t mutex;

void* producer(void* arg) {
	int i;
	for (i = 0; i < loops; i++) {
		pthread_mutex_lock(&mutex);
		while (count == 1)
			pthread_cond_wait(&empty, &mutex);
		put(i);
		pthread_cond_signal(&fill);
		pthread_mutex_unlock(&mutex);
	}
}
void* consumer(void* arg) {
	int i;
	for (i = 0; i < loops; i++) {
		pthread_mutex_lock(&mutex);
		while (count == 0)
			pthread_cond_wait(&fill, &mutex);
		int tmp = get();
		pthread_cond_signal(&empty);
		pthread_mutex_unlock(&mutex);
		printf("%d\n", tmp);
	}
}
```