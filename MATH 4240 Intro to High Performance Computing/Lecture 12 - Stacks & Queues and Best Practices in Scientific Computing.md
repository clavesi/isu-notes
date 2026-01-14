---
tags:
  - Notes
  - MATH4240
---
# Stacks & Queues and Best Practices in Scientific Computing
## Stacks and Queues
>[!info] Queue
>A ***queue*** or FIFO (first in, first out) is an abstract data type (ADT) that serves as a collection of elements, with two principal operations: **push** (or **enqueue**), which adds an element to the end of the queue, and **pop** (or **dequeue**), which removes the first element at the front of the queue.

> [!info] Stack
> A ***stack*** or LIFO (last in, first out) is an ADT that serves as a collection of elements with two principal operations: **push**, which adds and element to the collection, and **pop**, which removes the last element that was added.

Using a [[Lecture 11 - More on Pointers, Makefiles, and Linked Lists#Linked Lists|linked list]] from last lecture
```c
// ===== main.c =====
int main() {
	node* top = NULL;
	
	int option=0;
	while(option != 6) {
		ExecuteOption(option, &top);
		Option = QueryOption();
	}
	
	DeleteStack(&top);
	return 0;
}

// ===== DisplayOptions.c =====
void DisplayOptions() {
	printf("\n 0 - List Options");
	printf("\n 1 - Push");
	printf("\n 2 - Pop");
	printf("\n 3 - Peek");
	printf("\n 4 - Display");
	printf("\n 5 - Get Stack size");
	printf("\n 6 - Exit");
	printf("\n");
}

// ===== Option.c =====
int QueryOption() {
	int option;
	printf("ENTER CHOICE: ");
	scanf("%i", &option);
	return option;
}

void ExecuteOption(const int option, node** top) {
	int value;
	switch (option) {
		case 0: // Display available options
			DisplayOptions();
			break;
		case 1: // Enter a new value then push new node to stack
			printf("Enter value: ");
			scanf("%i", &value);
			Push(value, &top);
			break;
		case 2: // Pop top value off of stack
			if (*top != NULL) {
				Pop(top, &value);
				printf("Pop value = %i\n", value);
			} else {
				printf("Stack is empty.\n");
			}
			break;
		case 3: // Peek at top value on stack
			if((*top) != NULL) {
				value = Peek(*top);
				printf("Top value is %i\n", value);
			} else {
				printf("Stack is empty.\n");
			}
			break;
		case 4: // Display the entire stack
			DisplayStack(*top);
			break;
		case 5: // Print stack size
			GetStackSize(*top, &value);
			printf("Stack size is %i\n", value);
			break;
		case 6: // Do nothing here, but this causes code to end
			break;
		default:
			printf("Error: incorrect option. Try again.\n");
			break;
	}
}

// ===== Push.c =====
void Push(const int input, node** top) {
	if (*top == NULL) {
		*top = (node*)malloc(sizeof(struct node));
		
		(*top)->next = NULL;
		(*top)->value = input;
		(*top)->position = 1;
	} else {
		node* temp;
		temp = (node*)malloc(sizeof(struct node));
		
		temp->next = *top;
		temp->value = input;
		temp->position = 1;
		*top = temp;
		
		node* ptr = (*top)->next;
		while(ptr != NULL) {
			ptr->position = ptr->position+1;
			ptr = ptr->next;
		}
	}
}

// ===== Pop.c =====
void Pop(node** top, int* output) {
	node* temp = *top;
	
	if (temp == NULL) { return; }
	else { temp = temp->next; }
	
	*output = (*top)->value;
	free(*top);
	*top = temp;
	
	node* ptr = *top;
	while (ptr != NULL) {
		ptr->position = ptr->position-1;
		ptr = ptr->next;
	}
}

// ===== Peek.c =====
int Peek(node* top) {
	return top->value;
}

// ===== DisplayStack.c =====
void DisplayStack(node* top) {
	if (top == NULL) {
		printf("Stack is empty.\n");
	}
	
	printf(" ---------------------------------------------\n");
	printf(" |Pos :| Val :| Address : | Next: |\n");
	printf(" ---------------------------------------------\n");
	PrintNode(top);
	printf(" ---------------------------------------------\n");
}

void PrintNode(node* top) {
	printf(" |%3i |%3i |%15p |%15p |\n", top->position, top->value, top, top->next);
	if (top->next == NULL) { return; }
	PrintNode(top->next);
}

// ===== GetStackSize.c =====
void GetStackSize(node* top, int* stack_size) {
	if (top == NULL) { 
		*stack_size = 0;
		return;
	}
	
	if (top->next == NULL) {
		*stack_size = top->position;
		return;
	}
	 GetStackSize(top->next, stack_size);
}

// ===== DeleteStack.c =====
void DeleteStack(node** top) {
	node* temp;
	while (*top != NULL) {
		temp = *top;
		*top = (*top)->next;
		free(temp);
	}
	printf("\n Goodbye !\n\n");
}
```
```makefile
# ===== Makefile =====
CC = gcc
FFLAGS = -O3 -Wall
LFFLAG =
OBJECTS = main.o Option .o DisplayOptions .o Push.o Pop.o Peek.o DisplayStack .o GetStackSize .o DeleteStack .o

.PHONY: clean help

main.exe: $( OBJECTS )
	$(CC) $( LFLAGS) $( OBJECTS ) -o main.exe

%.o: %.c
	$(CC) $( FFLAGS) -c $<
	
clean:
	rm -f $( OBJECTS ) main.exe
```
## Best Practices in Scientific Computing
1. Write programs for people, not computers
Instead of 
```python
def rectangle_area(x1, y1, x2, y2)
```
write
```python
def rectangle_area(point1, point2)
```
*Corollary*: Give variables meaningful names that make the code easier to understand

2. Let the computer handle repetitive tasks
	Science often involves repetition of computational tasks such as processing large numbers of data files in the same way or regenerating figures each time new data is added to an existing analysis. Computers were invented to do these kinds of repetitive tasks but, even today, many scientists type the same commands in over and over again or click the same buttons repeatedly. In addition to wasting time, sooner or later even the most careful researcher will lose focus while doing this and make mistakes.
	*Solution*: write (and save) scripts that execute repetitive tasks. Makefiles are ideal for this.

3. Make incremental changes
	Unlike traditional commercial software developers, but very much like developers in open source projects or startups, scientific programmers usually don’t get their requirements from customers, and their requirements are rarely frozen. In fact, scientists often can’t know what their programs should do next until the current version has produced some results. This challenges design approaches that rely on specifying requirements in advance.
	*Solution*: use VCS like Git and push changes frequently. Set small short term goals and submit frequent changes. Use branches if necessary to make changes that are more experimental.

4. Don't repeat yourself (or others)
	Anything that is repeated in two or more places is more difficult to maintain. Every time a change or correction is made, multiple locations must be updated, which increases the chance of errors and inconsistencies. To avoid this, programmers follow the DRY Principle, for "don’t repeat yourself", which applies to both data and code.
	*Solution*: use header files that contain definitions that are used in multiple places. If code is repeated more than once, put it in a function. Then have different parts of the code call this function.

5. Plan for mistakes
	Mistakes are inevitable, so verifying and maintaining the validity of code over time is immensely challenging. The first line of defense is defensive programming. Experienced programmers add assertions to programs to check their operation, because experience has taught them that everyone (including their future self) makes mistakes. An assertion is simply a statement that something holds true at a particular point in a program; as the example below shows, assertions can be used to ensure that inputs are valid, outputs are consistent, and so on
	```python
	def sqrt_newton(x):
		"""This is Newton's method for solving f(s) = s^2 - x = 0"""
		assert (x>=0)
	```

6. Optimize software only after it works correctly
$$\textit{"Premature optimization is the root  of all evil "}- \text{Don Knuth}$$
	Today’s computers and software are so complex that even experts find it hard to predict which parts of any particular program will be performance bottlenecks. The most productive way to make code fast is therefore to make it work correctly, then determine whether it’s actually worth speeding it up.
	*Solution*: after writing correct code, use a **profiler** to determine the bottlenecks in your code. We will use **gprof** to do this.

7. Document the design and purpose, not mechanics
The following comment is not useful
```python
i = i + 1 # Increment the variable `i` by one.
```
The following comment is more useful
```python
def sqrt_newton(x):
	"""
	INPUT:  x (a non-negative real number)
	OUTPUT: x (a non-negative real number) 
		that is an approximation to the square root of x
		
	This is Newton's method for solving f(s) = s^2 - x = 0
	"""
```

8. Collaborate
	In the same way that having manuscripts reviewed by other scientists can reduce errors and make research easier to understand, reviews of source code can eliminate bugs and improve readability.
## Lab Assignment
Develop a program with *stack* (be creative), with documentation, submit both source codes and screenshot.