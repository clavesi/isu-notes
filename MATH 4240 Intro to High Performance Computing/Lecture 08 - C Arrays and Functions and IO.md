---
tags:
  - Notes
  - MATH4240
---
# Lecture 8 -
## Header `<math.h>`
```c
#include <math.h>
#include <stdio.h>

int main() {
	const double pi = 4.0* atan (1.0);  
	double x1 = sqrt (17.3) ;  
	double x2 = pow (4.5 ,3);  
	double x3 = fabs ( -45.401);  
	double x4 = cos (0.25* pi);  
	 
	printf (" pi = %23.16 e\n",pi);  
	printf (" x1 = %23.16 e\n",x1);  
	printf (" x2 = %23.16 e\n",x2);  
	printf (" x3 = %23.16 e\n",x3);  
	printf (" x4 = %23.16 e\n",x4);  
	return 0;  
}
```
## Arrays in C
```c
// Declaration of an array of ints of length 10
int arr[10];

// Set first element
arr[0] = -5;

// Set fourth element
arr[3] = 18;
```
Arrays are stored sequentially in memory. This means that the above array of 10 integers consumes a single 40-byte block of memory (assuming 32-bit integers). When you access an array with `arr[N]`, the computer knows where `arr[0]` is stored and then uses `N*sizeof(int)` as an offset to get the index.
**Warning**: If you try to access an out of bounds index, the compiler lets you know; all it knows are offsets. However, the program may crash at runtime, called an _overflow_.

```c
# include <stdio .h>  
int main ()  
	{  
	int factorial [10];  
	int i;  
	// compute some factorials  
	factorial [0] = 1;  
	for (i=1; i<10; i++)  
	{  
		factorial[i] = factorial[i-1] * i;  
	}  
	// output each array element ’s value  
	for (i=0; i<10; i++)  
	{  
		printf(" factorial [%i] = %i\n",i, factorial[i]);  
	}  
	return 0;  
}
```

We can also directly initialize a list
```c
// Length = 5
double balance[] = {1000.0, 2.0, 3.4, 7.0, 50.0};
```

### Multidimensional Arrays
We can do multidimensional arrays
```c
int arr[10][10];
arr[0][0] =5;
arr[3][4] = 18;
arr[9][9] = -1928;
```
Again, this is all stored in a single continuous block of memory. In memory, it's arranged with the elements of the rightmost index next to each other, i.e. `arr[1][8]` comes right before `arr[1][9]`. It's efficient to access memory which is near other recently accessed memory. This means that the most efficient way to read through a chunk of the array is to vary the rightmost index the most frequently since that will access elements that are near each other in memory.

Consider the 2x3 matrix
$$A=\begin{bmatrix}
10 & 20 & 30\\40 & 50 &60
\end{bmatrix}$$
In C, this 2D array could be declared and initialized as follows:
```c
int A[2][3] = {{10, 20, 30}, {40, 50, 60}};
```
Suppose the array storage starts art memory location 3401. This is how the 2D array would be laid out in memory.
```
loc 3401 A[0][0] = 10  
loc 3402 A[0][1] = 20  
loc 3403 A[0][2] = 30  
loc 3404 A[1][0] = 40  
loc 3405 A[1][1] = 50  
loc 3406 A[1][2] = 60
```

This means that if we want to loop through the array, the most efficient approach is as follows:
```c
for (int i=0; i<2; i++) {
	for (int j=0; j<3; j++) {
		printf("A[%i][%i] = %i\n",i,j,A[i][j]);
	}
}
```
## Functions in C
In C, functions have to be declared above its usage in a file. This is in comparison to other languages like Java where you can put the function below its usage. However, you can also just declare the function with its names and parameters and then implement somewhere else.

```c
int main ()  
{  
	// function declaration  
	int binomial(int n, int k);  
	
	// Pascal ’s triangle  
	printf("\n Pascal ’s Triangle :\n\n");  
	for (int n=0; n<=10; n++)  
	for (int k=0; k<=n; k++)  
	{  
		int ans = binomial(n,k);  
		printf("%5i", ans);  
		if (k==n)  
		{ 
			printf("\n");
		}  
	}  
	printf("\n");  
	return 0;  
}

// function implementation
int binomial(int n, int k) {
	// function declaration
	int factorial(int n);
	
	return factorial(n) / (factorial(k)*factorial(n-k));
}

// recursive factorial function
int factorial(int n) {
	if (n <= 1) {
		return -1;
	} else {
		return n*factorial(n-1);
	}
}
```
## Simple I/O in C
```c
int main() {
	double A[2][3] = {{-10, -20, 30}, {-40, 50, -60}};

	// Write file
	FILE* outfile = fopen("out1.data", "w");
	for (int i=0; i<2; i++) {
		for(int j=0; j<3; j++) {
			fprintf(outfile, "%23.16e\n", A[i][j]);
		}
	}
	fclose(outfile);

	// Read file
	FILE* infile = fopen("out1.data", "r");
	for (int i=0; i<2; i++) {
		for(int j=0; j<3; j++) {
			double z;
			fscanf(infile, "%1f", &z);
			&[i][j] z;
			printf()
		}
	}
	printf("B[%i][%i] = %8.4f\n", i, j, B[i][j]);
	
	return 0;
}
```

Simple user prompt
```c
int main ()  
{  
	int a;  
	
	printf(" Please input an integer value: ");  
	scanf("%i", &a);  
	printf("You entered : %i\n", a);  
	  
	return 0;  
}
```