---
tags:
  - Notes
  - MATH4240
---
# More on Finding Eigenvalues and Locality in Computer Memory
## More on Finding Eigenvalues
Using the *power iteration algorithm* to find the largest eigenvalue from [[Lecture 13 - Matrix Struct and Finding Eigenvalues#^bc524e|last class]]. 

We can get the **shifted inverse power iteration** which
1. Apply the power iteration method to $A^{-1}$. 
	*Note*: $A^{-1}$ has eigenvalues 
$$\frac{1}{\lambda_{j}}$$
	and the same eigenvectors as $A$. Therefore, power iteration method will give an approximation to $\lambda_{n}^{-1}$.
2. Apply the power iteration method to
$$(A-\mu I)^{-1}$$
	*Note*: $(A-\mu I)^{-1}$ has eigenvalues
$$(\lambda_{j}-\mu)^{-1}$$
	and the same eigenvectors as $A$. Therefore, power iteration method will give an approximation to $(\lambda_{m}-\mu)^{-1}$ where $m$ is the index such that
$$\lvert \lambda_{m}-\mu \rvert = \min_{1\leq j\leq n}\lvert\lambda_{j}-\mu \rvert$$
*Key improvement*: the closer $\mu$ is to the eigenvalue of interest, $\lambda_{k}$, the faster this method will converge.
INPUT: $\mu\in\mathbb{R},\ \mathbf{v}^{(0)}\in\mathbb{R}^n$, `TOL`, `MaxIters`, $A\in\mathbb{R}^{n\times n}$ (real and symmetric)
OUTPUT: $\lambda^{(k)}$ (approximation to closest eigenvalue to $\mu, \lambda_{m}$, after $k$ iterations)
$$
\begin{align}
&\mathbf{v}^{(0)}=\frac{\mathbf{v}^{(0)}}{\lVert \mathbf{v}^{(0)}\rVert} \quad \text{and}\quad\lambda^{(0)}=\left[\mathbf{v}^{(0)}\right]^TA\mathbf{v}^{(0)}\\
&\text{mstop}=0 \quad \text{and}\quad k=0 \\
&\text{while} \quad\text{mstop}==0 \quad\text{ do} \\
&\qquad k=k+1 \\
&\qquad \text{Solve}\quad (A-\mu I)\mathbf{w}=\mathbf{v}^{(k-1)},\ \mathbf{v}^{(k)}=\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert},\ \text{and } \lambda^{(k)}=\left[\mathbf{v}^{(k)}\right]^TA\mathbf{v}^{(k)} \\
&\qquad \text{if}\quad |\lambda^{(k)}-\lambda^{(k-1)}|<\text{TOL} \quad\text{or}\quad k==\text{MaxIters} \quad\text{then} \\
&\qquad\qquad \text{mstop}=1 \\
&\qquad\text{end if} \\
&\text{end while}
\end{align}
$$

Which can then be improved using the **Rayleigh Quotient iteration**, which instead of fixing a value of $\mu$, updates the value of $\mu$ as we iterate using the [[Lecture 13 - Matrix Struct and Finding Eigenvalues#^3aa5f4|Rayleigh quotient]].
INPUT: $\mathbf{v}^{(0)}\in\mathbb{R}^n$, `TOL`, `MaxIters`, $A\in\mathbb{R}^{n\times n}$ (real and symmetric)
OUTPUT: $\lambda^{(k)}$ (approximation to closest eigenvalue to $\mu, \lambda_{m}$, after $k$ iterations)
$$
\begin{align}
&\mathbf{v}^{(0)}=\frac{\mathbf{v}^{(0)}}{\lVert \mathbf{v}^{(0)}\rVert} \quad \text{and}\quad\lambda^{(0)}=\left[\mathbf{v}^{(0)}\right]^TA\mathbf{v}^{(0)}\\
&\text{mstop}=0 \quad \text{and}\quad k=0 \\
&\text{while} \quad\text{mstop}==0 \quad\text{ do} \\
&\qquad k=k+1 \\
&\qquad \text{Solve}\quad (A-\lambda^{(k-1)}I)\mathbf{w}=\mathbf{v}^{(k-1)},\ \mathbf{v}^{(k)}=\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert},\ \text{and } \lambda^{(k)}=\left[\mathbf{v}^{(k)}\right]^TA\mathbf{v}^{(k)} \\
&\qquad \text{if}\quad |\lambda^{(k)}-\lambda^{(k-1)}|<\text{TOL} \quad\text{or}\quad k==\text{MaxIters} \quad\text{then} \\
&\qquad\qquad \text{mstop}=1 \\
&\qquad\text{end if} \\
&\text{end while}
\end{align}
$$
### Convergence Rates
#### Power Iteration
Suppose that $|\lambda^{(1)}| > |\lambda^{(2)}| \geq \lambda^{(3)}\geq \cdots \geq \lambda^{(N)}$ and that $\mathbf{v}_{1}\cdot \mathbf{v}^{(0)}\neq 0$. Then the power iteration after $k$ steps produces an approximate eigenvector and eigenvalue that satisfies:
$$\lVert \mathbf{v}^{(k)}-\mathbf{v}_{1} \rVert=O\left( \left\lvert\frac{\lambda_{2}}{\lambda_{1}}\right\rvert^k \right)
\quad\text{and}\quad 
\lvert \lambda^{(k)}-\lambda_{1} \rvert=O\left( \left\lvert\frac{\lambda_{2}}{\lambda_{1}}\right\rvert^{2k}\right)$$
Another way to say this is the following
$$
\lim_{ k \to \infty } \frac{\lvert \lambda^{(k+1)}-\lambda_{1} \rvert}{\lvert \lambda^{(k)}-\lambda_{1} \rvert} = c\left\lvert\frac{\lambda_{2}}{\lambda_{1}}\right\rvert^{2}
$$
#### Shifted Inverse Power Iteration
Suppose that $\lambda_{j}$ is the eigenvalue closest to $\mu$ and $\lambda-k$ is the next closest:
$$\lvert\lambda_{j}-\mu\rvert < \lvert\lambda_{k}-\mu\rvert \leq \lvert\lambda_{i}-\mu\rvert\quad \forall i\neq j$$
Assume $\mathbf{v}_{j}\cdot \mathbf{v}^{(0)} \neq 0$. The shifted inverse iteration produces at step $k$ the following approximations:
$$\lVert \mathbf{v}^{(k)}-\mathbf{v}_{j} \rVert=O\left( \left\lvert\frac{\lambda_{j}-\mu}{\lambda_{k}-\mu}\right\rvert^k \right)
\quad\text{and}\quad 
\lvert \lambda^{(k)}-\lambda_{j} \rvert=O\left( \left\lvert\frac{\lambda_{j}-\mu}{\lambda_{k}-\mu}\right\rvert^{2k}\right)$$
Another way to say this is the following
$$
\lim_{ k \to \infty } \frac{\lvert \lambda^{(k+1)}-\lambda_{j} \rvert}{\lvert \lambda^{(k)}-\lambda_{j} \rvert} = c\left\lvert\frac{\lambda_{j}-\mu}{\lambda_{k}-\mu}\right\rvert^{2}
$$
#### Rayleigh Quotient Iteration
If $\mathbf{v}^{(0)}$ is sufficiently close to the eigenvector $\mathbf{v}_{j}$ of $A$ then the Rayleigh quotient iteration produces approximations that satisfy:
$$\lVert \mathbf{v}^{(k+1)}-\mathbf{v}_{j} \rVert=O\left(\lVert \mathbf{v}^{(k)}-\mathbf{v}_{j} \rVert^3 \right)
\quad\text{and}\quad 
\lvert \lambda^{(k+1)}-\lambda_{1} \rvert=O\left( \lvert \lambda^{(k)}-\lambda_{j} \rvert^3 \right)$$
Another way to say this is the following
$$
\lim_{ k \to \infty } \frac{\lvert \lambda^{(k+1)}-\lambda_{j} \rvert}{\lvert \lambda^{(k)}-\lambda_{j} \rvert^3} = c
$$
## **Locality*** in Computer Memory
$$
\begin{align}
\mathbf{Kilo}\quad &= \text{thousand }(10^3)\\
\mathbf{Mega}\quad &= \text{million }(10^6)\\
\mathbf{Giga}\quad &= \text{billion }(10^9)\\
\mathbf{Tera}\quad &= \text{trillion }(10^{12})\\
\mathbf{Peta}\quad &= (10^{15})\\
\mathbf{Exa}\quad &= (10^{18})\\
\end{align}
$$
Processor speeds usually measured in *Gigahertz* these days with *Hertz* being cycles per second. One operation may take a few cycles. So a 1GHz processor can do $>100,000,000$ floating point operations per second ($>100$ Megaflop/s).

**High-performance computing (HPC)** often means heavy-duty computing on clusters or supercomputers with hundreds of thousands of cores. [Here are the top 500 supercomputers in the world](http://top500.org).

Not too long ago, counting **flops** was the best way to measure performance for scientific computing.
*Example*: Computing matrix-matrix product $C=AB$. 
If $A,B$ are $N\times N$, then so is $C$. 
Each element $c_{ij}$ is the inner product of
1. $i^{th}$ row of $A$
2. $j^{th}$ column of $B$.
Requires $N$ multiplications and $N-1$ additions to compute $c_{ij}$.
$N^2$ elements in $C$ $\implies$ requires $O(N^3)$ floating point operations.
If $N=10,000=10^4\implies N^3=10^{12}$ (> 1000 seconds on 1GHz processor)
But these days, the bottleneck is often getting data to and from the processor!
*Note*: Each element of $A$ and $B$ is used $N$ times.

### Memory Hierarchy
A CPU **register** is a memory location within the CPU itself, which means it provides very fast access to the information it contains. Only the most immediate set of information (current instruction and a few pieces of data) is in the registers.

The CPU **cache** is special memory that is smaller and faster than the normal main memory (RAM) and that is housed closer to the CPU. By maintaining a copy of parts of what is in main memory (RAM), it allows quicker access to some information. As far as the logic of a program goes, the cache doesn’t really exist; we always request information from main memory (RAM). The cache just makes it so that sometimes those memory requests come back extra fast.

The main memory **RAM** generally runs significantly slower than the CPU - each time the CPU has to access main memory, it can represent a significant slow down.

While main memory needs power to persist, **secondary memory** is the general term for things like solid state drives, hard drives, CD drives, flash drives, etc... that can store information long term. Not only can they retain information without power, they also allow more information to be stored in less space and with less cost. Unfortunately, these technologies are all slower than main memory. Information stored in secondary memory must be loaded into main memory (RAM) before the processor can access it.

Each byte in memory has an address, which is an integer. On 32-bit machines, registers can only store
$$2^{32}=4,294,967,296\approx \text{4 billion distinct addresses}$$
which means at most 4 GB of memory can be addressed.
Newer machines often have more RAM, leading to the need for 64-bit architectures (8 bytes for addresses), which store
$$2^{64}=1.844674407370955\times 10^{19}\text{ distinct addresses}$$
which is more than an exabyte of memory!

The **central processing unit (CPU)** 
- Executes instructions such as add or multiply,
- Takes data from registers, performs operations, stores back to registers
Transferring between registers and processor is very fast
- Different types of registers
	- integer, floating point
	- instruction registers
	- address registers
Data and instructions must be transferred between other memory and registers as needed.

Between registers and memory, there are 2 or 3 levels of cache, each larger but slower, with access times:
- Registers: 1 cycle
- L1 cache: a few cycles
- L2 cache: ~10 cycles
- (Main) memory: ~250 cycles
- Hard drive: ~1000s of cycles

**Latency** is the period of time that one component in a system is spinning its wheels waiting for another component. Latency, therefore, is wasted time.
**Throughput** is the amount of work that can be completed per unit time.
We use *parallelism* to hide latency and increase throughput. Even a single core machine has lots of things going on at once like pipelined operations, executing/fetching/storing, prefetching future instructions, prefetching data into cache.

We want to reduce memory fetches by reusing data in cache as much as possible. This requires **temporal locality**. For example, in Python, if `len(x)` is larger than cache size
```python
z = 0.0
w = 0.0
for i in range(len(x)):
	z = z + x[i]
for i in range(len(x)):
	w = w + 3.0*x[i]
```
should be rewritten as
```python
for i in range(len(x)):
	z = z + x[i]
	w = w + 3.0*x[i]
```
Although note both of these are bad since they should be written using numpy like 
```python
z = np.sum(x)
w = 3*z
```

When data is brought into cache, more than 1 value is fetched at a time. A **cache line** typically holds 64 or 128 consecutive bytes (8 or 16 floats). L1 cache might hold a 1000 cache lines.
A **cache miss** occurs if the value you need next is not in cache. This causes another cache line to be brought from higher up in the hierarchy and may displace some variables currently in cache. Those cache lines will first have to be written back to memory.
*Bottom line*: It's good to do lots of work on each set of data while in cache, before it has to be written back.

It's also good to organize so that data consecutive in memory is used together when possible. If data you need is scattered throughout memory, many cache lines will be needed and will contain data you don't need. This is **spatial locality**.

*Spatial example 1*:
```c
#include <stdlib.h>
#include <stdio.h>
#incluse <assert.h>
#include <time.h>
#include "matrix.h"

int main() {
	// Get dimensions
	int NumRows;
	int NumCols;
	printf("Input number of rows:");
	scanf("%i", &NumRows);
	printf("Input number of columns:");
	scanf("%i", &NumCols);
	assert(NumRows > 0); assert(NumCols > 0);
	
	// Matrices
	matrix A = new_matrix(NumRows, NumCols);
	clock_t time0, time1, time2;
	
	// Matrix set
	time0 = clock();
	for (int i=1; i <= NumRows; i++) {
		for (int j=1; j <= NumCols; j++) {
			mget(A,i,j) = 1.0;
		}
	}
	time1 = clock();
	for (int i=1; i <= NumRows; i++) {
		for (int j=1; j <= NumCols; j++) {
			mget(A,i,j) = 1.0;
		}
	}
	time2 = clock();
	
	// Report times
	double cpu_time1 = ((double)(time1 - time0)) / ((double)(CLOCKS_PER_SEC));
	double cpu_time2 = ((double)(time2 - time1)) / ((double)(CLOCKS_PER_SEC));
	printf(" cpu_time1 = %11.5e\n", cpu_time1 );
	printf(" cpu_time2 = %11.5e\n", cpu_time2 );
}

// For 10,000 x 10,000
// cpu_time1 = 1.19541e-01
// cpu_time2 = 1.38493e+00
```
We see that it took 11 times longer for it to do it the second time since the relevant variables were most likely no longer in cache.

*Spatial example 2*:
```c
#include <stdlib.h>
#include <stdio.h>
#incluse <assert.h>
#include <time.h>
#include "matrix.h"

matrix matrix_mult(const matrix* A, const matrix* B) {
	const int rowsA = A->rows;
	const int colsA = A->cols;
	const int rowsB = B->rows;
	const int colsB = B->cols;
	assert(colsA==rowsB);
	matrix C = new_matrix(rowsA, colsB);
	
	for (int i=1; i<rowsA; i++) {
		for (int j=1; i<colsB; i++) {
			for (int k=1; i<colsA; i++) {
				mget(C,i,j) += mgetp(A,i,k) * mgetp(B,k,j);*
			}
		}
	}
	
	return C;
}

matrix matrix_mult_v2(const matrix* A, const matrix* B) {
	const int rowsA = A->rows;
	const int colsA = A->cols;
	const int rowsB = B->rows;
	const int colsB = B->cols;
	assert(colsA==rowsB);
	matrix C = new_matrix(rowsA, colsB);

	matrix Btranspose = new_matrix(rowsB, colsB);
	for (int i=1; i <= rowsA; i++) {
		 for (int j=1; j <= colsB; j++) {
			 mget(Btranspose,i,j) = mgetp(B,j,i);
		}
	}
	
	for (int i=1; i <= rowsA; i++) {
		for (int j=1; j <= colsB; j++) {
			for (int k=1; k <= colsA; k++) {
				mget(C,i,j) += mgetp(A,i,k) * mget(Btranspose,j,k);
			}
		}
	}
	
	return C;
}

int main() {
	// Get dimensions
	int NumRows;
	int NumCols;
	printf("Input number of rows:");
	scanf("%i", &NumRows);
	printf("Input number of columns:");
	scanf("%i", &NumCols);
	assert(NumRows > 0); assert(NumCols > 0);
	
	// Matrices
	srand((unsigned)time(NULL));
	matrix A = new_matrix(NumRows, NumCols);
	for (int j=1; j <= A.cols; j++) {
		mget(A,i,j) = (double)rand() / (double)RAND_MAX;
	}
	
	// Clock times
	clock_t time0, time1, time2;
	
	// Matrix multiply
	time0 = clock();
	matrix_mult(&A, &A);
	time1 = clock();
	matrix_mult_v2(&A, &A);
	time2 = clock();
	
	// Report times
	double cpu_time1 = ((double)(time1 - time0)) / ((double)(CLOCKS_PER_SEC));
	double cpu_time2 = ((double)(time2 - time1)) / ((double)(CLOCKS_PER_SEC));
	printf(" cpu_time1 = %11.5e\n", cpu_time1 );
	printf(" cpu_time2 = %11.5e\n", cpu_time2 );
}

// For 1000 x 1000
// cpu_time1 = 7.43073e+00
// cpu_time2 = 1.03023e+00
```
Here, the more efficient v2 function is 7 times faster than the simple matrix multiplication you're taught to do.
## Assignment
Add two functions to the `matrix` files from last assignment with documentation
1. power iteration `powerIteration(vec v, A, Tol, MaxIters)`
	1. Show $\lambda_{1},A$
2. shifted inverse power iteration `inversePowerIteration(mu, vec v, A, Tol, MaxIters)`
	1. Show $\mu,A$, and computed eigenvalue.
Apply them to the matrix ($x=5x5$) from last assignment.
Say `TOL`=$10^{-5}$ and `MaxIters`=1000.
Submit source codes, screenshots.