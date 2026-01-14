---
tags:
  - Notes
  - CS327
---
# Commands

./ means current directory

../ means parent directory

~ means home directory

More command line commands

- mkdir - make directory
- rmdir - remove directory
- cp - copy
- mv - move (rename)
    - `mv file1 dest_dir`
    - `mv file1 file2 ... dest_dir`
- rm - remove files
- cat - concat files together
    - `cat file1 file2 …`
- less/more - display file with pagination
- ssh

In Unix and Windows, a process is a name for an executing program

For this class, the OS will allocate some memory for the process. The process cannot read/write/execute outside of this allocated memory.

Each process has its own set of open files, including 3 special files.

1. Standard Input (stdin) - The default place to read from
2. Standard Output (stdout) - The default place to write output to
3. Standard error (stderr) - The default place to to write error messages

### Redirection

For any command or program you can send the output to a file (redirect to) using
> cmd args > outfile

you can also append to an output file using
> cmd args … >> outfile

For any command or program you can read input from a file (as if the user typed it)
> cmd args < infile

For any program or command you can link them together white pipes. That is, you can send the output of one program to the input of another.
> cmdA | cmdB

> ls -l | fgrep -l xyzpy

# C

1. Jobs - many jobs still require it
    1. Legacy code
    2. Still the best language in situations like embedded systems
2. Today, some applications are still written in C.
    1. Linux kernel
    2. Device drivers
3. Techniques are still useful
    1. There are certain concepts in C/C++ that cannot be taught in other languages like Java, e.g. memory management

Then he started yapping about some history and how C and C++ came to be.

When C came to be, it was a very modern programming language.

- Flow control (branches and loops)
- User defined procedures (functions)
- User defined basic data structures (structs)
- Economy of expression
- Easy to compile… into difficult machine language

Bottom line, in C, the programmer is always right. There is very little error checking.

## Comparing C and Java

- Operators and syntax are similar, but beware of subtle differences in both syntax and semantics.
- Both store programs in a text file and code can be divided between files.
- Java compiles to byte code and executed in a virtual machine
- C compiles to native machine code
- Java is object-oriented, C is not

Some Java features not in C

- Type safety
- Bounds checking
- Garbage collection

C programs are like Java programs where everything is in one class and declared static.

## Hello World in C

```c
/* A simple comment */
#include <stdio>
main() {
	printf("Hello World\\n");
}
```

> gcc hello.c
> ./a.out