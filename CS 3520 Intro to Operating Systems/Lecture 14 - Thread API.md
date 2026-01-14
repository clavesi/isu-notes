---
tags:
  - Notes
  - CS3520
---
# Thread API
Concurrency is difficult since developers need support to create safe multi-threaded programs. 

We first look at a common API for threads called POSIX pthreads. After this, we will examine how systems implement libraries that provide multi-threading support.

The __thread library__ provides the API for creating and managing threads. It can be implemented in two places:
- Entirely in user space, the library requires no special OS support
- OS supported, uses system calls to operate at kernel level
Examples of common thread libraries:
- POSIX pthreads: can be implemented at user level or kernel level
- Windows threads: implemented at kernel level
- Java threads: JVM implements threads using thread libraries available on host system
## pthreads
The __Portable Operating System Interface (POSIX)__ are a set of standards for OS APIs.

__pthreads__ provide API for thread creation and synchronization
- API specifies behavior of the thread library, implementation is up to the development of the library
- Available on many Unix-like OSes (Linux, Unix, BSD, MacOS)

To use pthreads in Linux
```c
#include <pthread.h>
```
and compile and link with the pthread library
```bash
gcc myprogram.c -lpthread
```

To create a new thread, use `pthread_create()`
```c
#include <pthread.h>
int pthread_create(pthread_t* thread, 
				   const pthread_attr_t* attr, 
				   void* (*start_routine)(void*),
				   void* arg);
```
- `thread` points to a buffer that stores the ID of the new thread
- `attr` points to a structure containing the attributes of the new thread
	- If `attr` is `NULL`, the thread is created with default attributes
- The new thread starts execution by invoking `start_routine()`
- `arg` is a pointer to the argument of `start_routine()`
	- If multiple arguments are needed, `arg` points to a data structure that contains all arguments
- Returns `0` on success and an error number on error

The new thread executes concurrently with the parent thread and runs until one of the following happens:
- It returns from `start_routine()`
- It calls `pthread_exit()`
- Any of the threads in the process calls `exit()` or the main thread performs a return from `main()`. This causes the termination of all threads in the process.

An example usage:
```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

void *my_thread (void *arg)
{
	char *msg = (char *) arg;
	printf("Thread says \%s\n", msg);
}

int main (int argc, char *argv[])
	{ pthread_t t;
	char msg[20] = "Hello World";
	pthread_create(&t, NULL, my_thread, msg);
	sleep(3); //what happens if this statement is removed?
	return 0;
}
```

To exit a thread, use `pthread_exit()`
```c
void pthread_exit(void* retval);
```
This terminates the calling thread
- The function returns a value via `retval` that is available to another thread in the same process that calls `pthread_join()`
- The function does not return to the caller

```c
int pthread_join(pthread_t th, void** retval);
```
Wait for a thread to terminate
- `th`: the thread to wait for
- If `retval` is not `NULL`, then `pthread_join()` copies the exit status of the target thread into the location pointed to by `retval`
- Returns `0` on success and an error number on error
- When a thread terminates, its TCB is not deallocated until another thread performs `pthread_join()` on it

An example `pthread_join()` usage
```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

int h;

void* thread_start(void* arg) {
	int* id = (int*) arg;
	while (n != *id);
	printf("Thread %d \n", *id);
	n--;
	pthread_exit(NULL);
}

int main()
{
	n = 0;
	int id1=1;
	int id2=2;
	int id3=3;
	
	pthread_t t1, t2, t3;
	printf("Parent creating threads\n");
	pthread_create(&t1, NULL, thread_start, &id1);
	pthread_create(&t2, NULL, thread_start, &id2);
	pthread_create(&t3, NULL, thread_start, &id3);
	printf("Threads created\n");
	
	n = 3;
	pthread_join(t1, NULL);
	pthread_join(t2, NULL);
	pthread_join(t3, NULL);
	printf("Threads are done\n");
	return 0;
}
```
## Locks
__Locks__ provide mutual exclusion to a critical section of code
- Mutual exclusion—only one thread at a time
- Critical section—a section of code that can only be executed by one thread at a time and the thread must execute the code to completion before another thread can enter
Shared variables can be accessed in a critical section ^302609

To initialize a lock
```c
int pthread_mutex_init(pthread_mutex_t* mutex, const pthread_mutexattr_t* mutexattr);
```
This functions initializes a mutex lock
- First parameter is a pointer to the mutex
- Second parameter specifies the attributes of the mutex
	- If `mutexattr` is `NULL`, default attributes are used
- Return `0` on success; otherwise, an error number is returned
```c
int pthread_mutex_destroy(pthread_mutex_t* mutex);
```
This function destroys a mutex
- The mutex must be unlocked when called
- Attempting to destroy a locked mutex results in undefined behavior
- Return `0` on success; otherwise, an error number is returned

Using lock to create a critical section
```c
int pthread_mutex_lock(pthread_mutex_t* mutex);
```
Acquire the mutex lock
- If the mutex is unlocked, it becomes locked and owned by the calling thread
- If the mutex is already locked, the calling thead blocks until the mutex is unlocked
- Return `0` on success; otherwise, an error number is returned
```c
int pthread_mutex_unlock(pthread_mutex_t* mutex);
```
Release the mutex lock
- This function unlocks a mutex if called by the owning thread
	- An error will be returned if the mutex is owned by another thread
- Return `0` on success; otherwise, an error number is returned
```c
include <stdio.h>
#include <pthread.h>

static volatile int counter = 0;
pthread_mutex_t mutex;

void *mythread(void *arg) {
	printf("thread %s: begin\n", (char *) arg);
	for (int i = 0; i < 1e7; i++) {
		pthread_mutex_lock(&mutex);
		counter++;
		pthread_mutex_unlock(&mutex);
	}
	printf("thread %s: end\n", (char *) arg);
	return NULL;
}

int main() {
	pthread_t p1, p2;
	

	printf("main: begin\n");
	pthread_mutex_init(&mutex,NULL);
	
	pthread_create(&p1, NULL, mythread, "A");
	pthread_create(&p2, NULL, mythread, "B");
	
	pthread_join(p1, NULL);
	pthread_join(p2, NULL);
	Pthread_mutex_destroy(&mutex);
	
	printf("main: done with both (counter = %d)\n", counter);
	return 0;
}
```
## Condition Variables
Condition variables are used to put a thread to sleep until another thread signals it
```c
// Wait for signal
int pthread_cond_wait(pthread_cond_t* cond, pthread_mutex_t* mutex);

// Send signal
int pthread_cond_signal(pthread_cond_t* cond);
```