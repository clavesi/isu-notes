---
tags:
  - Notes
  - MATH4240
---
# Profiling with gprof, More on Code Optimization, and Intro to Parallel Computing
## Profiling with gprof 
*Example*: Given this program
```c
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#include "matrix.h"

int main()
{
	// Get dimensions
	int N;
	printf("Input N: ");
	scanf("%d", &N);
	assert(N > 0);
	
	// Create matrix
	matrix create_random_matrix(const int, const int);
	matrix A = create_random_matrix(N, N);
	
	// Clock times
	clock_t time0, time1, time2;
	
	// Matrix multiply
	time0 = clock();
	matrix_mult(&A, &A);
	time1 = clock();
	matrix_mult_v2(&A, &A);
	time2 = clock();
	
	double cpu_time1 = ((double)(time1 - time0)) / ((double)CLOCKS_PER_SEC);
	double cpu_time2 = ((double)(time2 - time1)) / ((double)CLOCKS_PER_SEC);
	printf(" cpu_time1 = %11.5e seconds\n", cpu_time1);
	printf(" cpu_time2 = %11.5e seconds\n", cpu_time2);
	
	delete_matrix(&A);
	
	return 0;
}

  

matrix create_random_matrix(const int rows, const int cols)
{
	srand((unsigned)time(NULL));
	matrix A = new_matrix(rows, cols);
	  
	for (int i = 1; i <= rows; i++)
	{
		for (int j = 1; j <= cols; j++)
		{
			mget(A, i, j) = (double)rand() / (double)RAND_MAX;
		}
	}
	
	return A;
}
```
Then run
```
$ make

$ main.exe
Input N: 2000
cpu_time1 = 1.90496e+02
cpu_time2 = 1.18643e+01

$ ls
./ gmon.out main.exe*  ...
# gmon.out made from -pg command in Makefile

$ gprof main.exe gmount.out > analysis.txt
# gprof used and outputted to analysis.txt

$ more analysis.txt
Flat profile:  

Each sample counts as 0.01 seconds.  
  %   cumulative    self             self     total  
 time   seconds    seconds   calls  Ts/call  Ts/call  name  
 94.48    134.17    134.17                            matrix_mult  
  5.61    142.14    7.97                              matrix_mult_v2  
  0.01    142.16    0.02                              create_random_matrix  
  0.00    142.16    0.00         1     0.00     0.00  new_matrix  

  %             the percentage of the total running time of the program used by
 time			this function.  

 cumulative     a running sum of the number of seconds accounted for by this
  seconds		function and those listed above it.  

  self          the number of seconds accounted for by this function alone.
 seconds		This is the major sort for this listing.  

 calls          the number of times this function was invoked, if this function
				is profiled, else blank.
```


*Another example*:
```c
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#include "matrix.h"
#include "trimatrix.h"

int main()
{
	srand((unsigned)time(NULL));
	int N = 50;
	
	// Create a random symmetric matrix
	matrix A = new_matrix(N, N);
	
	for (int i = 1; i <= N; i++)
	{
		for (int j = i; j <= N; j++)
		{
			double tmp = (double)rand() / (double)RAND_MAX;
			tmp = (double)((int)(tmp * 10000.0)) / 10000.0;
			mget(A, i, j) = tmp;
		}
	}
	
	for (int i = 1; i <= N; i++)
	{
		for (int j = 1; j < i; j++)
		{
			mget(A, i, j) = mget(A, j, i);
		}
	}
	
	void QRA(trimatrix * T);
	void Hessenberg(const matrix * A, trimatrix * T);
	
	trimatrix T = new_trimatrix(N);
	Hessenberg(&A, &T);
	QRA(&T);
	printf("\n Eigenvalues of A:\n");
	for (int i = 1; i <= N; i++)
	{
		printf(" lambda (%3i) = %24.16e\n", i, tget(&T, i, i));
	}
	printf("\n");
	
	return 0;
}
```
Then run
```
$ ...

$ gprof main.exe gmon.out > analysis2.txt

$ more analysis2.txt
Flat profile:  

Each sample counts as 0.01 seconds.  
  %    cumulative    self              self     total  
 time    seconds    seconds    calls  ms/call  ms/call  name  
 64.53       4.09      4.09      569     7.19    11.02  QRdecomp  
 34.40       6.27      2.18      569     3.83     3.83  Householder  
  0.63       6.31      0.04                             Hessenberg  
  0.47       6.34      0.03      569     0.05     0.05  matrix_mult_to_trimatrix  
  0.00       6.34      0.00   501505     0.00     0.00  tget  
  0.00       6.34      0.00    92074     0.00     0.00  tset  
  0.00       6.34      0.00     2277     0.00     0.00  new_matrix  
  0.00       6.34      0.00     1466     0.00     0.00  delete_trimatrix  
  0.00       6.34      0.00      868     0.00     0.00  FindZero  
  0.00       6.34      0.00      598     0.00     0.00  grab_sub_trimatrix  
  0.00       6.34      0.00      573     0.00     0.00  delete_vector  
  0.00       6.34      0.00      573     0.00     0.00  new_vector  
  0.00       6.34      0.00      570     0.00     0.00  delete_matrix  
  0.00       6.34      0.00      569     0.00     0.00  GetShift  
  0.00       6.34      0.00      299     0.00     0.00  merge_sub_trimatrix  
12
```
## More on Code Optimization
### Block Matrix-Matrix Multiply
We discussed previously how to more efficiently handle matrix-matrix multiplication. For large matrices, the big problem is being able to load the matrix into cache, which could then result in lots of cache misses, which causes an increase in latency.

In order to reduce the size of the matrix, we can divide it into blocks and then block multiply:
$$
\begin{align}
C &= AB \\
\begin{bmatrix}
C_{11} & C_{12}\\ C_{21} & C_{22}
\end{bmatrix} &= \begin{bmatrix}
A_{11} & A_{12}\\ A_{21} & A_{22}
\end{bmatrix}\begin{bmatrix}
B_{11} & B_{12}\\ B_{21} & B_{22}
\end{bmatrix} \\
\implies C_{ij} &= A_{i1}B_{1j} + A_{i2}B_{2j}
\end{align}
$$
So that when the blocks $A_{11}$ and $B_{11}$ are in cache, we can compute the $A_{11}B_{11}$ part of $C_{11}=A_{11}B_{11}+A_{12}B_{12}$.

Thus we might next bring in $B_{12}$ and compute the $A_{11}B_{12}$ part of $C_{12}=A_{11}B_{12}+A_{12}B_{22}$.
### Transpose
Our simple method of doing the transpose was
```c
for (int i = 1; i <= N; i++) {
	for (int j = 1; j <= N; j++) {
		mget(B,j,i) = mget(A,i,j);
	}
}
```
which is just accessing $A$ by column (which is good), but $B$ by row (which is bad). Switching the loop order just flips them, so that's no dice either.

Better to do it in blocks
$$
\begin{bmatrix}
B_{11} & B_{12}\\ B_{21} & B_{22}
\end{bmatrix} = \begin{bmatrix}
A_{11} & A_{12}\\ A_{21} & A_{22}
\end{bmatrix}^\intercal=\begin{bmatrix}
A_{11}^{\intercal} & A_{12^{\intercal}}\\ A_{21}^{\intercal} & A_{22}^{\intercal}
\end{bmatrix}
$$
We can implement this by **strip-mining** and then applying **loop reordering**.

A single loop can be **strip-mined**, which means to break it up into blocks of consecutive elements:
Write
```c
for (int i = 1; i <= N; i++) {
	vget(v,i) = vget(w,i);
}
```
as (assume `N%stride==0`)
```c
for (int ii=1; ii < N; ii += stride) {
	for (int i = ii; i < ii + stride; i++) {
		vget(v,i) = vget(w,i);
	}
}
```

A double loop (like what we need for matrix transpose) can be **strip-mined** by strip-mining each loop separately:
Write
```c
for (int i=1; i <= N; i++) {
	for (int j = 1; j <= N; j++) {
		mget(B,j,i) = mget(A,i,j);
	}
}
```
as (assume `N%stride==0`)
```c
for (int ii=1; ii < N; ii += stride) {
	for (int i = ii; i < ii + stride; i++) {
		for (int jj=1; jj < N; jj += stride) {
			for (int j = jj; j < jj + stride; j++) {
				mget(B,j,i) = mget(A,i,j);
			}
		}
	}
}
```
Finally, re-order so that `ii` and `jj` loops are on the outside
```c
for (int ii=1; ii < N; ii += stride) {
	for (int jj=1; jj < N; jj += stride) {
		for (int i = ii; i < ii + stride; i++) {
			for (int j = jj; j < jj + stride; j++) {
				mget(B,j,i) = mget(A,i,j);
			}
		}
	}
}
```

Then testing these three versions
```c
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#include "matrix.h"

int main() {
	// Get dimensions
	int N = 0;
	int stride = 0;
	printf(" Input N: ");
	scanf("%i", &N);
	printf(" Input stride: ");
	scanf("%i", &stride);
	assert(N > 0);
	assert(stride > 0);
	assert(stride <= N);
	
	matrix A = new_matrix(N, N);
	matrix B = new_matrix(N, N);
	
	while (stride <= N && N % stride != 0) {
		stride = stride + 1;
	}
	
	printf(" N = %i\n", N);
	printf(" stride = %i\n", stride);
	
	// Stride 1 access
	clock_t time0 = clock();
	for (int i = 1; i <= N; i++) {
		for (int j = 1; j <= N; j++) {
			mget(B, j, i) = mget(A, i, j);
		}
	}
	clock_t time1 = clock();
	
	// Stride "stride" access (version 1)
	for (int ii = 1; ii < N; ii += stride) {
		for (int i = ii; i < ii + stride; i++) {
			for (int jj = 1; jj < N; jj += stride) {
				for (int j = jj; j < jj + stride; j++) {
					mget(B, j, i) = mget(A, i, j);
				}
			}
		}
	}
	clock_t time2 = clock();
	
	// Stride "stride" access (version 2)
	for (int ii = 1; ii < N; ii += stride) {
		for (int jj = 1; jj < N; jj += stride) {
			for (int i = ii; i < ii + stride; i++) {
				for (int j = jj; j < jj + stride; j++) {
					mget(B, j, i) = mget(A, i, j);
				}
			}
		}
	}
	clock_t time3 = clock();
	
	// Report times
	double cpu_time1 = (double)(time1 - time0) / (double)CLOCKS_PER_SEC;
	double cpu_time2 = (double)(time2 - time1) / (double)CLOCKS_PER_SEC;
	double cpu_time3 = (double)(time3 - time2) / (double)CLOCKS_PER_SEC;
	
	printf(" cpu_time1: %11.5e\n", cpu_time1);
	printf(" cpu_time2: %11.5e\n", cpu_time2);
	printf(" cpu_time3: %11.5e\n", cpu_time3);
	
	delete_matrix(&A);
	delete_matrix(&B);
	
	return 0;
}
```
We get the results
```
        Input N: 10000
   Input stride: 200
       N = 10000
  stride = 200
 cpu_time1: 7.36353e-01
 cpu_time2: 6.23861e-01
 cpu_time3: 4.65341e-01
```

However, the problem with strip-mining is that selecting the stride to get optimal performances may be difficult.

*Follow the golden rule:* "Premature optimization is the root of all evil." (Don Knuth)
Often it's necessary to rethink the algorithm in order to optimize code.
Once the code is working, determine which parts of the code can be improved and spend effort on these sections.
Use tools such as `gprof` to identify these bottlenecks.
### CPU time vs Throughput
If we compare `matrix_add()` and `matrix_mult_v2()`, (not putting code since it's just calling them with clocks and some minor math to get units)
```
Input N: 2000  

      Add:  
 CPU time: 2.29370e-02 (sec)  
     rate: 1.74391e+02 (megaflop/sec)  
     
 Multiply:  
 CPU time: 8.88753e+00 (sec)  
     rate: 1.79982e+03 (megaflop/sec)
```
We see
1. Addition is faster, roughly 387.476 times
2. Multiply is more efficient in the sense of doing more FP operations per second, roughly 10.3206 times.
	- More flops per memory access => higher throughput
## Intro to Parallel Computing
###  Parallel Processing
![[pp-sharedmemory.png]]
*Shared memory*:
- All processors (or processor cores) have access to the same memory
- Multicore chip: separate L1 caches, L2 might be shared


![[pp-distributedmemory.png]]
*Distributed memory*:
- Each processor has its own memory and caches
- Transferring data between processors is slow
- Examples: clusters of computers, supercomputers


![[pp-distributedsharedmemory.png]]
*Distributed shared memory*:
- A distributed collection of shared memory processors
- Sometimes called a hybrid system
- Modern supercomputers use this model
### Multi-thread computing
>[!info] Thread
>A **thread of execution** is the smallest sequence of programmed instructions that can be managed independently by a scheduler. Multiple threads can exist within the same process, executing concurrently (one starting before others finish) and share resources such as memory. The threads of a process share the processes executable code and the values of its variables at any given time.
>On a multiprocessor or multicore system, multiple threads can be executed in parallel, with every processor or core executing separate threads simultaneously.

A thread is a smaller unit of program instructions. They may be spawned and destroyed as the computing proceeds.

Languages like *OpenMP*.

There are some issues:
- Limited to modest number of cores when memory is shared
- Multiple threads have access to the same data, which is convenient and fast, but
	- You need to make sure they don't conflict (e.g. two threads should not write to the same location at the same time)
	- You need to make sure some operations are done in the proper order!
- May need *cache coherence*: if Thread 1 changes $x$ in its private cache, other threads might need to see this changed value

A **process** is a thread that also has its own private address space. Multiple processes are often running on a single computer.
- For distributed memory parallel computers, a single computation must be tackled with multiple processes because of memory layout
- Larger cost is creating and destroying processes
- Greater latency in sharing data
- Processes communicate by *passing messages*
	- Languages like *MPI* (messaging passage interface)
- Again, this causes some issues
	- Often more complicated to program
	- High cost of data communication between processes
	- Want to maximize processing on local data relative to communication with other processes
	- Often need to partition problem into subdomains (e.g. domain decomposition for PDEs)
	- Generally requires *coarse grain parallelism*
## Lab Assignment
None I guess? Wasn't in class but there wasn't a Canvas assignment.