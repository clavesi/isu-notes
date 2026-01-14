---
tags:
  - Notes
  - CS3520
---
# Process API (Chapter 5)
## Process Tree
Every process is created by another process (except to root process).

Every process must have a __parent__, by default the parent is the process that created it (the __child__ process).

When a process is created, it starts in an __initial state__ and when it terminates it goes to a __final (zombie) state__. The final state is required because we can't delete the PCB immediately, the parent may want information such as the exit code.

If a parent terminates before the child, the child becomes an __orphan__ process and the root process becomes its parent.
## Process System Calls
POSIX (Portable Operating System Interface) is the standard programming interface provided by UNIX systems.
- fork()
- exec()
- wait()
### fork()
Create another process (child) that is a _copy_ of the current process (parent)
```c
pid_t fork(void);
```
Creates a new process by duplicating the calling process. Child process has a __copy__ of parent's address space.
On success:
- Both parent and child continue execution at the point of return from `fork()`
- Returns pid of the child process to the parent process; returns 0 to child process
On failure:
- Child is not created; returns -1 to parent and the parent continues
```c
#include <stdio.h>
#include <stdlib.h>
#include <uistd.h>

int main(int args, char *argv[]) {
	printf("hello world (pid:%d)\n", (int) getpid());
	int rc = fork();
	if (rc < 0) { // fork failed; exit
		fprintf(stderr, "fork failed\n");
		exit(1);
	} else if (rc == 0) { // child new process
		printf("hello, I am child (pid:%d)\n", (int) getpid());
	} else { // parent
		printf("hello, I am parent of %d (pid:%d)\n", rc, (int) getpid());
	}
	return 0;
}
```
### exec()
Change the program of the currently executing process
```c
int exec(const char *pathname, char *const argv[]);
```
Replaces the current program with a new one. Command line arguments are passed in `argv`.
On success:
- The process is running a new program
- The function does not return (nowhere to return since the caller is gone)
On failure:
- Functions returns -1
Example usage:
```c
// First argument is always the name of the executable
char *args[]={"wc", "README", 0};
execvp("wc", args);
```
### wait()
Do nothing until a child process has terminated
```c
pid_t wait(int *wstatus);
```
Suspend execution of the parent until one of its children terminates.
On success:
- Returns pid of the child process that terminated
- `wstatus` is populated with information about the way the child process terminated

If a process has terminated, but the parent has not called `wait()`, the process becomes a __zombie__.
If the parent terminated without calling `wait()`, the child process becomes an __orphan__, and a system process (systemd in Linux) becomes the parent
### Interprocess Communication (pipe())
A pipe is a unidirectional data channel that can be used to communicate from one process to another.
- Sender puts data to one end (the write-end of the pipe)
- Receiver gets data from the other end (the read-end of the pipe)
Common example is the shell, it creates two children and pipes standard out (e.g. printf) of one into standard in (e.g. read) of other.
```c
int pipe(int p[2]);
```
Creates communication channel
Typical usage is right before calling fork, each process must close the ends of the pipe it is not using.
On success:
- `p[0]` is file description of read size of pipe, `p[1]` is write side of pipe
- Returns 0
On failure:
- Returns -1

Pipe Creation
![[pipecreation.png]]
### dupe()
```c
int dup(int fd);
```
Returns new file descriptor that is the lowest numbered available descriptor. New file descriptor refers to the same source as `fd` did previously. For example, closing standard out(1) and then calling `dup(fd)` will cause all calls to printf to be directed to what `fd` pointed to.
On success:
- New file description pointers to source of provided file descriptor
- Returns new file descriptor
On failure:
- Returns -1