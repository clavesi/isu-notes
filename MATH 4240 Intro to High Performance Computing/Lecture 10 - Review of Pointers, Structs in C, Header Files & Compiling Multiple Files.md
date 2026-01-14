---
tags:
  - Notes
  - MATH4240
---
# Review of Pointers, Structs in C, Header Files & Compiling Multiple Files
## Review of Pointers
Just look at [[Lecture 09 - More Arrays, Switch Statements, and Pointers#Intro to Pointers|Lecture 09]]
## Structs
>[!info] struct
>A `struct` in the C programming language is a complex data type declaration that defines a physically grouped list of variables to be placed under one name in a block of memory, allowing the different variables to be accessed via a single pointer.

```c
struct employee {
	int age;
	int salary;
	char name[12];
	char address[6][20];
};

struct fraction {
	int numerator;
	int denominator;
};
```

_Example_: Points and triangles
```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

// typedef (struct point) point
// creates an alias for `struct point` so you don't have to repeat it everywhere
typedef struct point point;
struct point {
	double x;
	double y;
};

typedef struct triangle triangle;
struct triangle {
	point node1;
	point node2;
	point node3;
	double area;
};

int main() {
	triangle t;
	t.node1.x = 0.0;  t.node1.y = 0.0;
	t.node2.x = -0.5; t.node2.y = 0.5;
	t.node3.x = -1.0; t.node3.y = 2.5;

	void compute_area(triangle* tri);
	compute_area(&t);

	printf("\n triangle node #1: ( %12.5e, %12.e )", t.node1.x, t.node1.y);
	printf("\n triangle node #2: ( %12.5e, %12.e )", t.node2.x, t.node3.y);
	printf("\n triangle node #3: ( %12.5e, %12.e )", t.node3.x, t.node3.y);
	printf("\n area = %12.5e\n\n", t.area);
	
	return 0;
}

void compute_area(triangle* t) {
	double u[3], v[3], w[3];
	u[0] = tri->node3.x - tri->node1.x;
	u[1] = tri->node3.y - tri->node1.y;
	u[2] = 0.0;
	
	v[0] = tri->node2.x - tri->node1.x;
	v[1] = tri->node2.y - tri->node1.y;
	v[2] = 0.0;

	void cross_prod(double u[], double v[], double w[]);
	tri->area = 0.5*fabs(w[2]);
}

void cross_prod(double u[], double v[], double w[]) {
	w[0] = u[1]*v[2] - u[2]*v[1];
	w[1] = u[2]*v[0] - u[0]*v[2];
	w[2] = u[0]*v[1] - u[1]*v[0];
}
```

_Example_: Fractions
```c
typedef struct fraction fraction;
struct fraction {
	int num;
	int den;
};

int main() {
	fraction a,b,sum;
	a.num = -1; a.den = 10;
	b.num = -3; b.den = 8;

	void fraction_add(const fraction* a, const fraction* b, fraction* sum);
	fraction_add(&a, &b, &sum);

	printf("\n %i/%i + %i/%i = %i/%i\n\n", a.num, a.den, b.num, b.den, sum.num, sum.den);
}

void fraction_add(const fraction* a, const fraction* b, fraction* sum) {
	sum->den = a->den * b->den;
	sum->num = (a->num * b->den) + (b->num * a->den);

	void fraction_reduce(fraction* sum);
	fraction_reduce(sum);
}

void fraction_reduce(fraction* sum) {
	void get_prime_factors(int n, int prime_list[], int* num_primes);

	if ( (sum->num < 0) && (sum->den < 0)) {
		sum->num = abs(sum->num);
		sum->den = abs(sum->den);
	}
	
	int prime1[100];
	int num_prime_1;
	int msign1 = 1;
	if (sum->num < 0) { msign1 = -1; }
	sum->num = abs(sum->num);
	get_prime_factors(sum->num, prime1, &num_prime_1);

	int prime2[100];
	int num_prime_2;
	int msign2 = 1;
	if (sum->den < 0) { msign2 = -1; }
	sum->den = abs(sum->den);
	get_prime_factors(sum->den, prime2, &num_prime_2);
	
	int i=0;
	int j=0;
	int z1 = prime1[i];
	int z2 = prime2[j];
	while (i<num_prime_1 && j<num_prime_2) {
		if (z1==z2) {
			sum->num = sum->num/z1;
			sum->den = sum->den/z2;
			
			i++;
			j++;
			z1 = prime1[i];
			z2 = prime2[j];
		} else {
			if (z1 > z2) {
				j++;
				z2 = prime2[j];
			} else {
				i++;
				z1 = prime1[i];
			}
		}
	}
	
	sum->num = sum->num*msign1;
	sum->den = sum->den*msign2;
}

void get_prime_factors(int n, int prime_list[], int* num_primes) {
	*num_primes = 0;
	while (n%2 == 0) {
		prime_list[*num_primes] = 2;
		*num_primes = *num_primes + 1;
		n = n/2;
	}
	
	for (int i=3; i<=sqrt(n); i=i+2) {
		while (n%i == 0) {
			prime_list[*num_primes] = i;
			*num_primes = *num_primes + 1;
			n = n/i;
		}
	}
	
	if (n>2) {
		prime_list[*num_primes] = n;
		*num_primes = *num_primes + 1;
	}
}
```
## Header Files & Compiling Multiple Files
>[!info] Header Files (.h)
>A header file is a file with extension `.h` that contains C function declarations and macro definitions to be shared between several source files.

```c
# ===== fraction.h =====
#ifndef __FRACTION_H__
#define __FRACTION_H__
typedef struct fraction fraction;
struct fraction{
	int num;
	int den;
};
#endif

# ===== main.c =====
#include <stdio.h>
#include "fraction.h"

int main() {
	printf("\nI am in the **main** function.\n");
	
	fraction a, b, sum;
	a.num = -1; a.den = 10;
	b.num = -3; b.den = 8;
	
	void fraction_add(const fraction* a, const fraction* b, fraction* sum);
	fraction_add(&a, &b, &sum);

	printf("\n %i/%i + %i/%i = %i/%i\n\n", a.num, a.den, b.num, b.den, sum.num, sum.den);

	return 0;
}

# ===== fraction_add.c =====
#include <stdio.h>
#include "fraction.h"
void fraction_add(const fraction* a, const fraction* b, fraction* sum) {
	printf ("I am in the **fraction_add** function.\n");
	
	sum->den = a->den * b->den;
	sum->num = (a->num * b->den) + (b->num * a->den);

	void fraction_reduce(fraction* sum);
	fraction_reduce(sum);
}

# ===== fraction_reduce.c =====
#include <stdio.h>
#include <stdlib.h>
#include "fraction.h"
void fraction_reduce(fraction* sum) {
	printf ("I am in the **fraction_reduce** function.\n");
	
	void get_prime_factors(int n, int prime_list[], int* num_primes);

	if ( (sum->num < 0) && (sum->den < 0)) {
		sum->num = abs(sum->num);
		sum->den = abs(sum->den);
	}
	
	int prime1[100];
	int num_prime_1;
	int msign1 = 1;
	if (sum->num < 0) { msign1 = -1; }
	sum->num = abs(sum->num);
	get_prime_factors(sum->num, prime1, &num_prime_1);

	int prime2[100];
	int num_prime_2;
	int msign2 = 1;
	if (sum->den < 0) { msign2 = -1; }
	sum->den = abs(sum->den);
	get_prime_factors(sum->den, prime2, &num_prime_2);
	
	int i=0;
	int j=0;
	int z1 = prime1[i];
	int z2 = prime2[j];
	while (i<num_prime_1 && j<num_prime_2) {
		if (z1==z2) {
			sum->num = sum->num/z1;
			sum->den = sum->den/z2;
			
			i++;
			j++;
			z1 = prime1[i];
			z2 = prime2[j];
		} else {
			if (z1 > z2) {
				j++;
				z2 = prime2[j];
			} else {
				i++;
				z1 = prime1[i];
			}
		}
	}
	
	sum->num = sum->num*msign1;
	sum->den = sum->den*msign2;
}

# ===== get_prime_factors.c =====
#include <stdio.h>
#include <math.h>
void get_prime_factors(int n, int prime_list[], int* num_primes) {
	printf ("I am in the **get_prime_factors** function.\n");

	*num_primes = 0;
	while (n%2 == 0) {
		prime_list[*num_primes] = 2;
		*num_primes = *num_primes + 1;
		n = n/2;
	}
	
	for (int i=3; i<=sqrt(n); i=i+2) {
		while (n%i == 0) {
			prime_list[*num_primes] = i;
			*num_primes = *num_primes + 1;
			n = n/i;
		}
	}
	
	if (n>2) {
		prime_list[*num_primes] = n;
		*num_primes = *num_primes + 1;
	}
}
```

Now, we need to compile all four files and link them together into a single executable:
```shell
gcc fraction_add.c fraction_reduce.c get_prime_factors.c main.c -o main.exe
```

We can also separately compile
```shell
gcc -c fraction_add.c fraction_reduce.c get_prime_factors.c main.c
```
which creates object (`.o`) files for each. 
Then link these object files
```shell
gcc fraction_add.o fraction_reduce.o get_prime_factors.o main.o -o main.exe
```

An advantage of splitting these into files and compiling them separately (if we did `gcc -c` for each `.c` file) is that if we modify one, we only need to recompile that file. This makes a HUGE difference in big projects. Imagine having to recompile the entirety of Linux if you made a single spelling change in one file.

 We can use **Makefiles** to greatly simplify this process.