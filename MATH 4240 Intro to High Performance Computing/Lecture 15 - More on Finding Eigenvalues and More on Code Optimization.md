---
tags:
  - Notes
  - MATH4240
---
# More on Finding Eigenvalues and More on Code Optimization
## More on Finding Eigenvalues
>[!definition] Tridiagonal matrix
>In linear algebra, a **tridiagonal** matrix is a matrix that has nonzero elements only on the main diagonal, the first diagonal below this, and the first diagonal above the main line.
```c
# ===== trimatrix.h =====
#pragma once
typedef struct trimatrix trimatrix;
struct trimatrix {
	int rows;
	int cols;
	double* left;
	double* center;
	double* right;
};

typedef struct pentamatrix pentamatrix;
struct pentamatrix {
	int rows;
	int cols;
	double* left;
	double* leftleft;
	double* center;
	double* right;
	double* rightright;
};

# ===== trimatrix.c =====
#include "trimatrix.h"

trimatrix new_trimatrix(const int rows)
{
	trimatrix trimat;
	assert(rows > 0);
	trimat.rows = rows;
	trimat.cols = rows;
	trimat.left = (double*)malloc(sizeof(double) * rows);
	trimat.left = (double*)malloc(sizeof(double) * rows);
	trimat.center = (double*)malloc(sizeof(double) * rows);
	trimat.right = (double*)malloc(sizeof(double) * rows);
	  
	for (int i = 0; i < rows; i++)
	{
		trimat.left[i] = 0.0;
		trimat.center[i] = 0.0;
		trimat.right[i] = 0.0;
	}
	
	return trimat;
}

  

double tget(const trimatrix* trimat, const int i, const int j)

{
	if (i == j) {
		return trimat->center[i - 1];
	}
	else if (i == j + 1) {
		return trimat->left[i - 1];
	}
	else if (i == j - 1) {
		return trimat->right[i - 1];
	}
	else {
		return 0.0;
	}
}

  

void tset(trimatrix* trimat, const int i, const int j, const double val)
{
	if (i == j) {
		trimat->center[i - 1] = val;
	}
	else if (i == j + 1) {
		trimat->left[i - 1] = val;
	}
	else if (i == j - 1) {
		trimat->right[i - 1] = val;
	}
}

  

trimatrix grab_sub_trimatrix(trimatrix* T, int k1, int k2)
{
	const int size = k2 - k1 + 1;
	assert(T->rows > 0);
	assert(k1 > 0);
	assert(k2 >= k1);
	assert(k2 <= T->rows);
	
	trimatrix Tnew = new_trimatrix(size);
	const int shift = k1 - 1;
	
	tset(&Tnew, 1, 1, tget(T, 1 + shift, 1 + shift));
	tset(&Tnew, 1, 2, tget(T, 1 + shift, 2 + shift));
	for (int i = 2; i <= (size - 1); i++)
	{
		tset(&Tnew, i, i - 1, tget(T, i + shift, i + shift - 1));
		tset(&Tnew, i, i, tget(T, i + shift, i + shift));
		tset(&Tnew, i, i + 1, tget(T, i + shift, i + shift + 1));
	}
	tset(&Tnew, size, size - 1, tget(T, size + shift, size + shift - 1));
	tset(&Tnew, size, size, tget(T, size + shift, size + shift));
	
	return Tnew;
}

  

trimatrix merge_sub_trimatrix(trimatrix* T1, trimatrix* T2)
{
	const int k1 = T1->rows;
	assert(k1 > 0);
	const int k2 = T2->rows;
	assert(k2 > 0);
	const int N = k1 + k2;
	
	trimatrix T = new_trimatrix(N);
	
	tset(&T, 1, 1, tget(T1, 1, 1));
	tset(&T, 1, 2, tget(T1, 1, 2));
	for (int i = 2; i <= (k1 - 1); i++)
	{
		tset(&T, i, i - 1, tget(T1, i, i - 1));
		tset(&T, i, i, tget(T1, i, i));
		tset(&T, i, i + 1, tget(T1, i, i + 1));
	}
	tset(&T, k1, k1 - 1, tget(T1, k1, k1 - 1));
	tset(&T, k1, k1, tget(T1, k1, k1));
	
	tset(&T, k1 + 1, k1 + 1, tget(T2, 1, 1));
	tset(&T, k1 + 1, k1 + 2, tget(T2, 1, 2));
	for (int i = 2; i <= (k2 - 1); i++)
	{
		tset(&T, k1 + i, k1 + i - 1, tget(T2, i, i - 1));
		tset(&T, k1 + i, k1 + i, tget(T2, i, i));
		tset(&T, k1 + i, k1 + i + 1, tget(T2, i, i + 1));
	}
	tset(&T, k1 + k2, k1 + k2 - 1, tget(T2, k2, k2 - 1));
	tset(&T, k1 + k2, k1 + k2, tget(T2, k2, k2));
	
	return T;
}
```

>[!definition] Orthogonal matrices
>The matrix $Q \in \mathbb{R}^{N\times N}$ is **orthogonal** if the inverse of $Q$ is equal to its transpose
>$$Q^T=Q^{-1}$$
>Example: rotation matrix
>$$Q=\begin{bmatrix}
 \cos(\theta)& -\sin (\theta)\\
 \sin(\theta) & \cos(\theta)
\end{bmatrix},\quad
Q^T=\begin{bmatrix}
 \cos(\theta)& \sin (\theta)\\
 -\sin(\theta) & \cos(\theta)
\end{bmatrix},\quad
Q^TQ=\begin{bmatrix}
 1&0 \\
 0 &1
\end{bmatrix}$$

>[!info] QR Factorization
>The matrix $A \in \mathbb{R}^{N\times N}$ can be written as the product of an orthogonal matrix $Q$ and an upper triangular matrix $R$:
>$$A=QR$$
>This factorization is accomplished through the Gram-Schmidt process applied to the columns of $A$. If $A$ is invertible, then so is $R$. $Q$ is always invertible.

### Finding eigenvalues: Phase 1
Let $A \in \mathbb{R}^{N\times N}$ be a *real* and *symmetric* matrix.

*Idea #1*: It would be nice if we could easily find an orthogonal matrix $Q$ such that
$$Q^TAQ=\Lambda \iff A=Q\Lambda Q^T$$
where $\Lambda$ is the diagonal matrix of eigenvalues.

We know that such a $Q$ exists because the eigenvectors of a real symmetric matrix are mutually orthogonal.
However, finding $QA$ is hard. There is no simple algorithm that allows us to build $Q$ step-by-step.

*Idea #2*: What if we could find a finite sequence of (easily constructed) orthogonal matrices, $Q$, such that
$$Q^T_{N-2}\cdots Q_{3}^T Q_{2}^T Q_{1}^T A Q_{1}Q_{2}Q_{3}\cdots Q_{N-2}=T$$
where $T \in \mathbb{R}^{N\times N}$ is a *real*, *symmetric*, and *tridiagonal* matrix.

It turn out you can always do this in a finite number of steps, in fact $O(N)$ steps. Therefore, the total cost is $O(N^3)$, which is the same as Gaussian elimination.
```c
#include <stdlib.h>
#include <stdio.h>
#include <math.h>
#include <assert.h>
#include <time.h>

#include "matrix.h"
#include "trimatrix.h"

static inline double sign(const double x)
{
	if (x < 0.0)
	{
		return -1.0;
	}
	else
	{
		return 1.0;
	}
}

  

void Hessenberg(const matrix* Ain, trimatrix* T)
{
	const int N = Ain->rows;
	assert(N > 1);
	assert(N == Ain->cols);
	assert(N == T->rows);
	assert(N == T->cols);
	
	matrix A = new_matrix(N, N);
	for (int i = 1; i <= N; i++)
	{
		for (int j = 1; j <= N; j++)
		{
			mget(A, i, j) = mgetp(Ain, i, j);
		}
	}


	vector x = new_vector(N);
	vector v = new_vector(N);
	vector vTH1 = new_vector(N);
	vector Hv2 = new_vector(N);

	// Main loop
	for (int k = 1; k <= (N - 2); k++)
	{
		// Part 1: Construct reflector vector "v"
		for (int i = (k + 1); i <= N; i++)
		{
			vget(x, i - k) = mget(A, i, k);
		}
	
	  
		double normX = 0.0;
		for (int j = 1; j <= (N - k); j++)
		{
			normX += pow(vget(x, j), 2);
		}
		normX = sqrt(normX);
	
	  
	
		for (int j = 1; j <= (N - k); j++)
		{
			vget(v, j) = vget(x, j);
		}
		vget(v, 1) = vget(v, 1) + sign(vget(x, 1)) * normX;
	
		double normV = sqrt(pow(normX, 2) - pow(vget(x, 1), 2) + pow(vget(v, 1), 2));
	
		for (int j = 1; j <= (N - k); j++)
		{
			vget(v, j) = vget(v, j) / normV;
		}
	
	  
	
		// Part 2: apply reflector to (k+1):N by k:N block of A
		for (int i = 1; i <= (N + 1 - k); i++)
		{
			vget(vTH1, i) = 0.0;
			for (int j = (k + 1); j <= N; j++)
			{
				vget(vTH1, i) += vget(v, j - k) * mget(A, j, i - 1 + k);
			}
		}
	
	  
	
		for (int i = 1; i <= (N - k); i++)
		{
			for (int j = 1; j <= (N + 1 - k); j++)
			{
				int ishift = k + i;
				int jshift = (k - 1) + j;
				mget(A, ishift, jshift) -= 2.0 * vget(v, i) * vget(vTH1, j);
			}
		}
	
	  
	
		// Part 3: apply reflector to 1:N by (k+1):N block of A
		for (int i = 1; i <= N; i++)
		{
			vget(Hv2, i) = 0.0;
			for (int j = 1; j <= (N - k); j++)
			{
				vget(Hv2, i) += mget(A, i, j + k) * vget(v, j);
			}
		}
	
	  
	
		for (int i = 1; i <= N; i++)
		{
			for (int j = 1; j <= (N - k); j++)
			{
				int ishift = i;
				int jshift = j + k;
				mget(A, ishift, jshift) -= 2.0 * vget(Hv2, i) * vget(v, j);
			}
		}
	}

	tset(T, 1, 1, mget(A, 1, 1));
	tset(T, 1, 2, mget(A, 1, 2));
	for (int i = 2; i <= (N - 1); i++)
	{
		tset(T, i, i - 1, mget(A, i, i - 1));
		tset(T, i, i, mget(A, i, i));
		tset(T, i, i + 1, mget(A, i, i + 1));
	}
	tset(T, N, N - 1, mget(A, N, N - 1));
	tset(T, N, N, mget(A, N, N));

	delete_vector(&x);
	delete_vector(&v);
	delete_vector(&vTH1);
	delete_vector(&Hv2);
	delete_matrix(&A);
}
```
### Finding eigenvalues: Phase 2
Finding eigenvalues is equivalent to finding the roots of a polynomial (solve characteristic polynomial = 0).

Therefore, it should not be possible to find eigenvalues exactly in a finite number of steps—any method must naturally be iterative (i.e. Power iteration, etc...)

Then how do we go from a tridiagonal matrix $T$ that has the same eigenvalues as $A$ to a *diagonal* matrix $\Lambda$ that has the same eigenvalues as $A$?

*Idea*: repeatedly apply QR decomposition in the following manner:
$$
\begin{align}
&A^{(0)}=A \\
&\text{for}\quad k=1,2,3,\dots \quad do \\
&\qquad \text{Compute the QR factorization of } A^{(k-1)}:\quad Q^{(k)}R^{(k)}=A^{(k-1)} \\
&\qquad \text{Reassemble } A \text{ by multiplying in reverse order}: \quad A^{(k)}=R^{(k)}Q^{(k)} \\
&\text{end for}
\end{align}
$$
Notes:
- $A^{(k)} = R^{(k)}Q^{(k)}$, but $R^{(k)}=\left[Q^{(k)} \right]^\intercal A^{(k-1)}\implies A^{(k)}=\left[Q^{(k)} \right]^\intercal A^{(k-1)}Q^{(k)}$
- Therefore, $A^{(k-1)}$ and $A^{(k)}$ have the same eigenvalues
- As $k \to \infty,\ A^{(k)}\to A$

`QRA.c`
```c
#include <stdlib.h>
#include <assert.h>

#include "trimatrix.h"

void QRA(trimatrix* T)
{
	// function declarations
	matrix QRdecomp(matrix * A);
	int FindZero(trimatrix * T);
	double GetShift(trimatrix * T);
	
	// get size
	const int N = T->rows; assert(N == T->cols);
	
	if (N == 1)
	{
		return;
	}
	else
	{
		int k = FindZero(T); // see if we can deflate
		if (k == N) // can't deflate
		{
			// Find shift to improve convergence
			double mu = GetShift(T);
	
	  
	
			// Copy tridiagonal matrix into a bigger
			// matrix -- needed for QR step
			matrix R = new_matrix(N, N);
			mget(R, 1, 1) = tget(T, 1, 1);
			mget(R, 1, 2) = tget(T, 1, 2);
			for (int i = 2; i <= (N - 1); i++)
			{
				mget(R, i, i - 1) = tget(T, i, i - 1);
				mget(R, i, i) = tget(T, i, i);
				mget(R, i, i + 1) = tget(T, i, i + 1);
			}
			mget(R, N, N - 1) = tget(T, N, N - 1);
			mget(R, N, N) = tget(T, N, N);
	
	  
	
			// Subtract shift from bigger matrix
			for (int i = 1; i <= N; i++)
			{
				mget(R, i, i) -= mu;
			}
	
	  
	
			// QR factorization on bigger matrix
			matrix Q = QRdecomp(&R);
	
	  
	
			// Multiply Q and R in reverse order
			// and store in a new tridiagonal matrix
			delete_trimatrix(T);
			*T = matrix_mult_to_trimatrix(&R, &Q);
	
	  
	
			// Add the shift back in
			for (int i = 1; i <= N; i++)
			{
				tset(T, i, i, tget(T, i, i) + mu);
			}
	
	  
	
			// Recursive call to QR algorithm
			
			QRA(T);
			
		}
		else
		{
			// Split big T matrix into 2 submatrices
			trimatrix T1 = grab_sub_trimatrix(T, 1, k);
			trimatrix T2 = grab_sub_trimatrix(T, k + 1, N);
			
			// Call QR algorithm on each submatrix
			QRA(&T1);
			QRA(&T2);
			
			// Merge the result of each submatrix
			// back into larger matrix T
			delete_trimatrix(T);
			*T = merge_sub_trimatrix(&T1, &T2);
			delete_trimatrix(&T1);
			delete_trimatrix(&T2);
		}
	}
}
```

`main.c`
```c
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#include "trimatrix.h"

int main() {
	srand(time(NULL));
	int N = 0;
	printf(" Input N: ");
	scanf("%i", &N);
	assert(N > 1);
	
	// Create a random symmetric matrix
	matrix A = new_matrix(N, N);
	
	for (int i = 1; i <= N; i++)
	{
		for (int j = 1; j <= i; j++)
		{
		double tmp = ((double)rand()) / ((double)RAND_MAX);
		tmp = (double)((int)(10000.0 * tmp)) / 10000.0;
		mget(A, i, j) = tmp;
		}
	}
	
	for (int i = 1; i <= (N - 1); i++) 
	{
		for (int j = 1; j <= N; j++)
		{
		mget(A, i, j) = mget(A, j, i);
		}
	}
	
	// Hessenberg reduction to tridiagonal form
	trimatrix T = new_trimatrix(N);
	void Hessenberg(const matrix * A, trimatrix * T);
	Hessenberg(&A, &T);
	printf("\n");
	printf("Original Matrix:\n");
	print_matrix(&A);
	printf("Reduction to Triadiagonal Form:\n");
	print_trimatrix(&T);
	
	// QR Algorithm to find eigenvalues of T
	// which are the same as the eigenvalues of A
	void QRA(trimatrix * T);
	QRA(&T);
	printf("After QR Algorithm:\n");
	print_trimatrix(&T);
	
	return 0;
}
```
## More on Code Optimization
### Sample compiler optimization
See
https://gcc.gnu.org/onlinedocs/gcc-11.2.0/gcc/Optimize-Options.html#Optimize-Options
for a list of the gcc optimization flags.

Often `-02` or `-03` is used to include many common optimizations, where `-03` includes all of the `-02` optimizations and then more.
### Common subexpression elimination
`-fgcse` or `-02`, `-03` will replace:
```c
for (int i=0; i<N; i++) {
	y[i] = 2.0 * x[i] * pi;
}
```
by the machine code equivalent of
```c
pi2 = 2.0*pi;
for (int i=0; i<N; i++) {
	y[i] = pi2 *x[i];
}
```
*Note*: this may give slightly different results because computer arithmetic is non-commutative!
### Function inlining
`-finlinep-functions` (or `-03`) optimization flag will replace function calls by the corresponding code inline:
For example, if the following functions are defined somewhere:
```c
double f(double x) { return (x*x - 4.0); }
double fp(double x) { return (2.0*x); }
```
and then called as follows:
```c
// evaluate function and its derivative
double fx = f(x);
double fxprime = fp(x);
```
then the compiler will replace with the machine code equivalent of
```c
fx = x*x - 4.0;
fxprime = 2.0*x;
```
*Note*: Overhead of function call is avoided. This can make a big difference if $f(x)$ is repeatedly evaluated inside a loop.
## Lab Assignment
Use 6x6 matrix from last assignment with $A=LL^T$ and code from professor on Canvas
Apply QR to compute all the eigenvalues with two-phase computation
Show $A,T, \Lambda$
Submit screenshot