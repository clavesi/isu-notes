---
tags:
  - Notes
  - MATH4240
---
# More on Pointers, Makefiles, and Linked Lists
## More on Pointers
Code to swap integers and swap pointers
```c
#include <stdio.h>

void swap_nums(int* x, int* y) {
	int tmp;
	tmp = *x;
	*x = *y;
	*y = tmp;
}

void swap_pointers(char* x, char* y) {
	char* tmp;
	tmp = x;
	x = y;
	y = tmp;
}

int main ()
{
	int a = 3;
	int b = 4;
	swap_nums(&a, &b);
	printf("a is %d\n", a);
	printf("b is %d\n", b);
	
	char* s1 = "I should print second";
	char* s2 = "I should print first";
	swap_pointers(s1, s2);
	printf("s1 is %s\n", s1);
	printf("s2 is %s\n", s2);
	
	return 0;
}
```

Running this, we get
```
a is 4
b is 3
I should print second
I should print first
```
Clearly, something is wrong!
The mistake is that if we want to change the pointer and not the value it points to, you need to pass the pointer by reference, i.e. you need to pass the pointer to the pointer. So, the code for swapping pointers **should** be
```c
void swap_pointers(char** x, char** y) {
	char* tmp;    // temporary pointer
	tmp = *x;     // a dereference pointer-pointer is a pointer
	*x = *y;      // set x pointer to y pointer
	*y = *tmp;    // set y pointer to x pointer
}

int main ()
{
	char* s1 = "I should print second";
	char* s2 = "I should print first";
	swap_pointers(&s1, &s2);
	printf("s1 is %s\n", s1);
	printf("s2 is %s\n", s2);
	
	return 0;
}
```
## Makefiles
>[!info] Makefile
>A Makefile is a common way of automating software builds and other complex tasks with dependencies. A Makefile is itself a program in a special language.

Using last class' [[Lecture 10 - Review of Pointers, Structs in C, Header Files & Compiling Multiple Files#Header Files & Compiling Multiple Files|fractions]], the Makefile could look something like
```make
output.txt: main.exe
	./ main.exe > output.txt

main.exe: main.o fraction_add.o fraction_reduce.o get_prime_factors.o \
	gcc fraction_add.o fraction_reduce.o get_prime_factors.o main.o \ 
	-o main.exe

main.o: main.c
	gcc -c main.c
fraction_add.o: fraction_add.c
	gcc -c fraction_add.c
fraction_reduce.o: fraction_reduce.c
	gcc -c fraction_reduce .c
get_prime_factors.o: get_prime_factors.c
	gcc -c get_prime_factors.c
```
and run it with
```shell
rm -f *.o *.exe *.txt # remove old files

make main.exe
```
which will run all the commands needed for making `main.exe`

The structure of a Makefile is typically
```
target: dependencies
<TAB>    command(s) to make target
```
It's important to use **tab**, not spaces!

When you run `make target`, it
1. Makes sure all the dependencies are up to date (those that are also targets)
2. If target is *older* than any dependency, *recreate* it using specified commands
These rules are applied recursively.

If we were to run
```shell
make fraction_add.o
make get_prime_factors.o
make main.o
make main.exe
```
Then the only things required to compile `main.exe` is `fraction_reduce.o`, but not the other objects since they are up to date.

This can get pretty tiresome to write it all out, and can be very prone to mistakes. We can somewhat simplify this by using a **pattern rule**. For example, if we generally want to make `.o` files for all `.c` files, we can do
```make
output.txt: main.exe
	main.exe > output.txt

main.exe: main.o fraction_add.o fraction_reduce.o get_prime_factors.o \
	gcc fraction_add.o fraction_reduce.o get_prime_factors.o main.o \ 
	-o main.exe

%.o: %.c
	gcc -c $<
```
Here, we've collapsed the four similar makes into one line. So if we had this in a Makefile called `Makefile2`, we could do
```shell
make main.exe -f Makefile # use -f to use different Makefile
```
And we'll get the same result.

Even still, we had to manually add all the `.o` files twice for our `main.exe`, which is still error prone. However, we can define a **macro** to simplify even further
```make
OBJECTS = main.o fraction_add.o fraction_reduce.o get_prime_factors.o

output.txt: main.exe
	main.exe > output.txt

main.exe: $(OBJECTS) \
	gcc $(OBJECTS) -o main.exe

%.o: %.c
	gcc -c $<
```
By convention, macros are all-caps. Note that to use `OBJECTS` we must write `$(OBJECTS)`.

Even further use of macros
```make
CC = gcc
FFLAGS = -O3
LFFLAG =
OBJECTS = main.o fraction_add.o fraction_reduce.o get_prime_factors.o

output.txt: main.exe
	main.exe > output.txt

main.exe: $(OBJECTS) \
	$(CC) $(LFFLAGS) $(OBJECTS) -o main.exe

%.o: %.c
	$(CC) $(FFLAGS) $<
```
Here, we've added macros for the name of our C compiler command and for the compile flags and linking flags. Note: `-O3` means that the compiler will try to optimize code with optimizer level 3.

We can add two **phony** targets, a `clean` target and a `help` target, for further ease of use. A phony target is one that is not really the name of a file, rather it's just the name for a recipe to be executed when requested. Adding the `.PHONY` implicitly sets both as phony targets. Without it, in the case that a file named `clean` or `help` were ever created, it would be considered up to date and thus `make clean/help` would never run. Adding it as phony makes sure it will always run.
```make
CC = gcc
FFLAGS = -O3
LFFLAG =
OBJECTS = main.o fraction_add.o fraction_reduce.o get_prime_factors.o

.PHONY: clean help

output.txt: main.exe
	main.exe > output.txt

main.exe: $(OBJECTS) \
	$(CC) $(LFFLAGS) $(OBJECTS) -o main.exe

%.o: %.c
	$(CC) $(FFLAGS) $<
	
clean:
	rm -f $(OBJECTS) main.exe output.txt
	
help:
	@echo "Valid targets:"
	@echo " main.exe"
	@echo " main.o"
	@echo " fraction_add.o"
	@echo " fraction_reduce o"
	@echo " get_primes.o"
	@echo " clean: removes *.o, *.txt , and *.exe files"
```
- `make clean` will remove all the files generated by the Makefile
- `make help` will print to the terminal all the Makefile targets
## Linked Lists
```c
#ifndef __NODE_H__
#define __NODE_H__

typedef struct node node;
struct node {
	int position;
	int value;
	node* next;
};

int GetNumberOfNode();
void GenerateList(node** head, const int num_nodes);
void Print(const int forward, const node* head);
void PrintList(const node* head);
void ReversePrintList(const node* head);
int GetKey();
void SearchList(const node* head, const int key);
void DeleteList(node** head);

#endif
```

Note that in the slides, all these functions are in separate `.c` files. For this, I will put them all together.
```c
#include "node.h"

int main() {
	// Declare head of node
	node* head = NULL;
	
	// Set number of nodes and generate a new list
	const int num_nodes = GetNumberOfNodes();
	GenerateList(&head, num_nodes);
	
	// Print list
	Print(1, head); // forward print
	Print(0, head); // reverse list
	
	// Ask for a key, then search list
	if (num_nodes > 0) {
		const int key = GetKey();
		SearchList(head, key);
	}
	
	// Delete list
	DeleteList(&head);
}

int GetNumberOfNode();

void GenerateList(node** head, const int num_nodes) {
	node* temp;
	srand( time(NULL) );
	
	for (int i=0; i < num_nodes; i++) {
		temp = (node*)malloc(sizeof(node));
		temp->value = rand() % num_nodes;
		temp->position = 0;
		printf("%4i", temp->value);
		
		if (*head == NULL) {
			*head = temp;
			(*head)->next = NULL;
		} else {
			temp->next = *head;
			*head = temp;
		}
	}
	
	printf("\n");
	
	node* ptr = *head;
	int pos = 1;
	while(ptr != NULL) {
		ptr->position = pos;
		pos++;
		ptr = ptr->next;
	}
}

void Print(const int forward, const node* head) {
	if (head == NULL) {
		printf("List is empty.\n\n");
		return;
	}
	print("\n");
	printf(" ---------------------------------------------\n");
	printf(" |Pos :| Val :| Address : | Next: |\n");
	printf(" ---------------------------------------------\n");
	switch( forward )
	{
		case 0:
			ReversePrintList(head);
			break;
		case 1:
			PrintList(head);
			break;
		default :
			printf("\n Error: forward must be 0 or 1.\n");
			printf(" forward = %i\n", forward );
			exit (1);
	}
	printf(" ---------------------------------------------\n");
}

// Helper function
void PrintLine(const int pos, const int val, const node* head, const node* next) { 
	printf (" |%3i |%3i |%15p |%15p |\n",pos ,val ,head ,next);
}

void PrintList(const node* head) {
	PrintLine(head ->position, head->value, head, head ->next);
	if (head->next == NULL) { return; }
	PrintList(head->next);
}

void ReversePrintList(const node* head) {
	if (head->next == NULL) {
		PrintLine(head->position, head->value, head, head->next);
		return;
	}
	ReversePrintList(head->next);
	PrintLine(head->position, head->value, head, head->next);
}

int GetKey(){
	int key;
	printf("\n Enter key to search: ");
	scanf("%i", &key);
	return key;
}

void SearchList(const node* head, const int key) {
	if (head->value == key) {
		printf(" Key found at Position : %i\n", head->position);
	}
	
	if (head->next == NULL) {
		printf("\n");
		return;
	}

	SearchList(head->next, key);
}

void DeleteList(node** head) {
	node* temp;
	while (*head != NULL) {
		temp = *head;
		*head = (*head)->next;
		free(temp);
	}
}
```
Then has the Makefile, again note basically all the functions are in separate files (the prints are together)
```make
CC = gcc
FFLAGS = -O3 -Wall
LFFLAG =
OBJECTS = main.o GetNumberOfNodes.o GenerateList.o Print.o GetKey.o SearchList.o DeleteList.o

.PHONY: clean help

main.exe: $(OBJECTS)
	$(CC) $(LFLAGS) $(OBJECTS) -o main.exe

%.o: %.c
	$(CC) $(FFLAGS) -c $<

clean:
	rm -f $(OBJECTS) main.exe

help:
	@echo "Valid targets:"
	@echo " main.exe"
	@echo " main.o"
	@echo " GetNumberOfNodes.o"
	@echo " GenerateList.o"
	@echo " Print.o"
	@echo " GetKey.o"
	@echo " SearchList.o"
	@echo " DeleteList.o"
	@echo " clean: removes *.o and *.exe files"
```
## Assignment
Linked list, use characters as values. Have Makefile. Submit source code, makefile, and screenshot