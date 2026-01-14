---
tags:
  - Notes
  - CS327
---
# C

## Input

```c
#include <stdio.h>
int main() {
	char name{20};
	printf("Enter your name: ");
	gets(name);
	printf("Hello %s!\\n", name);
}
```
>\> gcc hello.c
>\> ./a.out

`gets()` is bad an unsafe

don’t know why he used that when most people use `scanf()`

The parameters to `printf()`
- %s - string
- %d - integer (decimal)
- %x - integer (hex)
- %c - character
- %f - float
- %p - memory address
## Compiling C source code

C source (hello.c) → Compiler (preprocessor, stdio.h) → Object files (hello.o) → Linker (stdio.lib) → Executable file (a.out)

```c
#include <stdio.h>
#define KILOS_PER_POUND 0.45359 // macro replacement

int main() {
	int pounds;
	printf("US lbs \\t UK st lbs \\t kg \\n");
	for(pounds=10; pounds<250; pounds+=10) {
		int stones = pounds / 14;
		int uklbs = pounds % 14;
		float kilo = pounds * KILOS_PER_POUND;
		printf("%d\\t %d and %d\\t %f\\n", pounds, stones, uklbs, kilo);
	}
}
```

A better version
```c
#include <stdio.h>
#define KILOS_PER_POUND 0.45359

int main() {
	int pounds;
	int tablesize;
	int index;
	printf("Enter table size: ");
	scanf("%d", &tablesize);
	for (pounds=10, index=0; index < tablesize; pounds+=10, index++) {
		printConversion(pounds);
	}
}

void printConversion(int pounds) {
	int stones = pounds / 14;
	int uklbs = pounds % 14;
	float kilo = pounds * KILOS_PER_POUND;
	printf("%d\\t %d\\t %d\\t %f\\n", pounds, stones, uklbs, kilo);
}
```
## Headers
green.c ↔ common.h ↔ blue.c
green.c + common.h → green.o
blue.c + common.h → blue.o
green.o + blue.o → a.out

>\> gcc -c green.c # produces green.o
>\> gcc -c blue.c # produces blue.o
>\> gcc green.o blue.o # produces a.out
## Splitting Your Program
- No two files have functions with the same name
    - Also true for global variables
- Use header files to make functions and variables visible to code in other files
- Unless creating a library, at least one file must contain a main function

## Make Files
Dependency and dependency graphs

project1
- data.o
    - Needs data.c and data.h
- main.o
    - Needs data.h and main.c and io.h
- io.o
    - Needs io.h and io.c

Make files are a simple way to make sure source files are compiled and linked in the right order.

More importantly, they tell you what has to be remade if any file changes are made in some but not all files.

Makefile
```makefile
project1: data.o main.o io.o
	gcc data.o main.o io.o -o project1
data.o: data.c data.h
	gcc -c data.c
main.o: data.h main.c io.h
	gcc -c main.c
io.o: io.h io.c
	gcc -c io.c

clean:
	rm -f main.o data.o io.o project1
```
>\> make
