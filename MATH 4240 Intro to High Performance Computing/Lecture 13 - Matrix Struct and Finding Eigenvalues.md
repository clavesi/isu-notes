---
tags:
  - Notes
  - MATH4240
---
# Matrix Struct and Finding Eigenvalues
## Matrix Struct
```c
// matrix.h

#ifndef __MATRIX_H__
#define __MATRIX_H__

typedef struct matrix matrix;
struct matrix {
	int rows;
	int cols;
	double* val;
};

typedef struct vector vector;
struct vector {
	int size;
	double* val;
};

// Shortcut evaluate functions
#define mget(mat,i,j) mat.val[(i-1)*mat.cols+(j-1)]
#define mgetp(mat,i,j) mat->val[(i-1)*mat->cols+(j-1)]
#define vget(vec,i) vec.val[(i-1)]
#define vgetp(vec,i) vec->val[(i-1)]
#define print_matrix(mat) print_matrix_full(mat,#mat);
#define print_vector(vec) print_vector_full(vec,#vec);
#define print_scalar(z) print_scalar_full(z,#z);

// Function declarations
matrix new_matrix(const int rows, const int cols);
void print_matrix_full(const matrix* mat, char* varname);
matrix matrix_add(const matrix* A, const matrix* B);
matrix matrix_subtract(const matrix* A, const matrix* B);
matrix matrix_mult(const matrix* A, const matrix* B);
matrix matrix_dot_mult(const matrix* A, const matrix* B);

vector new_vector(const int size);
void print_vector_full(const vector* mat, char* varname);
vector vector_add(const vector* x, const vector* y);
vector vector_subtract(const vector* x, const vector* y);
double vector_dot_mult(const vector* x, const vector* y);

void print_scalar_full(const double* z, char* varname);

vector matrix_vector_mult(const matrix* A, const vector* x);

vector solve(const matrix* A, const vector* b);

#endif
```

```c
// matrix.c

#include <stdio.h>
#include <stdlib.h>
#include <assert.h>
#include <math.h>
#include "matrix.h"

matrix new_matrix(const int rows, const int cols) {
	matrix mat;
	mat.rows = rows;
	mat.cols = cols;
	assert(rows > 0);
	assert(cols > 0);
	mat.val = (double*)malloc(sizeof(double) * rows * cols);
	
	for (int i = 0; i < rows * cols; i++) {
		mat.val[i] = 0.0;
	}

	return mat;
}

  

void print_matrix_full(const matrix* mat, char* varname) {
	assert(mat->rows > 0);
	assert(mat->cols > 0);
	printf("\n %.100s = \n", &varname[1]);
	
	for (int i = 1; i <= mat->rows; i++)
	{
		printf(" | ");
		for (int j = 1; j <= mat->cols; j++)
		{
			printf("%10.3e", mgetp(mat, i, j));
			if (j < mat->cols) {
				printf(", ");
			}
			else {
				printf(" ");
			}
		}
		printf("|\n");
	}
	printf("\n");
}

  

matrix matrix_add(const matrix* A, const matrix* B) {
	const int rows = A->rows;
	const int cols = A->cols;
	assert(rows == B->rows);
	assert(cols == B->cols);
	
	matrix C = new_matrix(rows, cols);
	
	for (int i = 1; i <= rows; i++)
	{
		for (int j = 1; j <= cols; j++)
		{
			mget(C, i, j) = mgetp(A, i, j) + mgetp(B, i, j);
		}
	}
	
	return C;

}

  

matrix matrix_sub(const matrix* A, const matrix* B) {
	const int rows = A->rows;
	const int cols = A->cols;
	assert(rows == B->rows);
	assert(cols == B->cols);
	
	matrix C = new_matrix(rows, cols);
	
	for (int i = 1; i <= rows; i++)
	{
		for (int j = 1; j <= cols; j++)
		{
			mget(C, i, j) = mgetp(A, i, j) - mgetp(B, i, j);
		}
	}
	
	return C;
}

  

matrix matrix_mult(const matrix* A, const matrix* B) {
	const int rowsA = A->rows;
	const int colsA = A->cols;
	const int rowsB = B->rows;
	const int colsB = B->cols;
	assert(colsA == rowsB);
	
	matrix C = new_matrix(rowsA, colsB);
	
	for (int i = 1; i <= rowsA; i++)
	{
		for (int j = 1; j <= colsB; j++)
		{
			for (int k = 1; k <= colsA; k++)
			{
				mget(C, i, j) += mgetp(A, i, k) * mgetp(B, k, j);
			}
		}
	}
	
	return C;
}

  

matrix matrix_dot_mult(const matrix* A, const matrix* B) {
	const int rows = A->rows;
	const int cols = A->cols;
	assert(rows == B->rows);
	assert(cols == B->cols);
	
	matrix C = new_matrix(rows, cols);
	
	for (int i = 1; i <= rows; i++)
	{
		for (int j = 1; j <= cols; j++)
		{
			mget(C, i, j) = mgetp(A, i, j) * mgetp(B, i, j);
		}
	}
	
	return C;
}

  

vector new_vector(const int size) {
	vector vec;
	vec.size = size;
	assert(size > 0);
	vec.val = (double*)malloc(sizeof(double) * size);
	
	for (int i = 0; i < size; i++)
	{
		vec.val[i] = 0.0;
	}
	
	return vec;
}

  

void print_vector_full(const vector* vec, char* varname) {
	assert(vec->size > 0);
	
	printf("\n");
	printf(" %.100s = \n", &varname[1]);
	printf(" | ");
	
	for (int i = 1; i <= vec->size; i++)
	{
		printf("%10.3e", vgetp(vec, i));
		if (i < vec->size) {
			printf(", ");
		}
	}
	
	printf(" |^T\n\n");

}

  

vector vector_add(const vector* x, const vector* y) {
	const int size = x->size;
	assert(size == y->size);
	
	vector z = new_vector(size);
	
	for (int i = 1; i <= size; i++)
	{
		vget(z, i) = vgetp(x, i) + vgetp(y, i);
	}
	
	return z;

}

vector vector_sub(const vector* x, const vector* y) {
	const int size = x->size;
	assert(size == y->size);
	
	vector z = new_vector(size);
	
	for (int i = 1; i <= size; i++)
	{
		vget(z, i) = vgetp(x, i) - vgetp(y, i);
	}
	
	return z;

}

double vector_dot_mult(const vector* x, const vector* y) {
	const int size = x->size;
	assert(size == y->size);
	
	double z = 0.0;
	for (int i = 1; i <= size; i++)
	{
		z += vgetp(x, i) * vgetp(y, i);
	}
	
	return z;
}

  

void print_scalar_full(const double* z, char* varname) {
	printf("\n %.100s =\n", &varname[1]);
	printf(" %10.3e \n\n", *z);
}

  

vector matrix_vector_mult(const matrix* A, const vector* x) {
	const int rows = A->rows;
	const int cols = A->cols;
	const int size = x->size;
	assert(cols == size);
	
	vector Ax = new_vector(rows);

	for (int i = 1; i <= rows; i++)
	{
		double tmp = 0.0;
		for (int j = 1; j <= size; j++)
		{
			tmp += mgetp(A, i, j) * vgetp(x, j);
		}
		vget(Ax, i) = tmp;
	}
	
	return Ax;
}

  

vector solve(const matrix* A, const vector* b) {
	const int rows = A->rows;
	const int cols = A->cols;
	const int size = b->size;
	assert(rows == cols);
	assert(rows == size);
	  
	vector x = new_vector(rows);

	// Loop over each column
	for (int i = 1; i <= (size - 1); i++)
	{
		// Select largest pivot in current column
		int p = i;
		double maxA = -100.0e0;
		
		for (int j = i; j <= size; j++)
		{
			double tmp = fabs(mgetp(A, j, i));
			if (tmp > maxA) {
				p = j;
				maxA = tmp;
			}
		}
		
		  
		
		// See if matrix is singular
		if (maxA <= 1.0e-14) {
			printf(" Cannot invert system!\n");
			exit(1);
		}
		
		  
		
		// Pivot (aka interchange rows)
		if (p != i) {
			for (int j = 1; j <= size; j++)
			{
				double tmp1 = mgetp(A, i, j);
				mgetp(A, i, j) = mgetp(A, p, j);
				mgetp(A, p, j) = tmp1;
			}
			
			double tmp2 = vgetp(b, i);
			vgetp(b, i) = vgetp(b, p);
			vgetp(b, p) = tmp2;
		}
	
	  
	
		// Eliminate below diagonal
		for (int j = (i + 1); j <= size; j++)
		{
			double dm = mgetp(A, j, i) / mgetp(A, i, i);
			for (int k = 1; k <= size; k++)
			{
				mgetp(A, j, k) = mgetp(A, j, k) - dm * mgetp(A, i, k);
			}
			vgetp(b, j) = vgetp(b, j) - dm * vgetp(b, i);
		}
	}
	
	  
	
	// Backward substitution
	vget(x, size) = vgetp(b, size) / mgetp(A, size, size);
	for (int j = 1; j <= (size - 1); j++)
	{
		double sum = 0.0e0;
		for (int k = (size - j + 1); k <= size; k++)
		{
			sum = sum + mgetp(A, size - j, k) * vget(x, k);
		}
		vget(x, size - j) = (vgetp(b, size - j) - sum) / mgetp(A, size - j, size - j);
	}
	
	return x;
}
```

then a main function might look like
```c
int main() {
	// Matrices
	matrix A = new_matrix(5, 5);
	matrix B = new_matrix(5, 5);

	for (int i = 1; i <= 5; i++) {
		for (int j = 1; j <= 5; j++) {
			mget(A, i, j) = -1.0 * (i == j) + 2.0 * (i - 1 == j) + 2.0 * (j - 1 == i);
			mget(B, i, j) = 2.0 * (i == j) + 1.0 * (i - 1 == j) + 1.0 * (j - 1 == i);
		}
	}

	// Print matrices
	print_matrix(&A);
	print_matrix(&B);
	
	// Add/ Subtract / Multiply matrices
	matrix Csum = matrix_add(&A, &B); print_matrix(&Csum);
	matrix Cdiff = matrix_sub(&A, &B); print_matrix(&Cdiff);
	matrix Cprod = matrix_mult(&A, &B); print_matrix(&Cprod);
	matrix Cdot = matrix_dot_mult(&A, &B); print_matrix(&Cdot);
	
	
	// Vectors
	vector x = new_vector(5);
	vector y = new_vector(5);
	vget(x, 1) = 1.0; vget(y, 1) = 1.0;
	vget(x, 2) = 0.0; vget(y, 2) = 2.0;
	vget(x, 3) = 1.0; vget(y, 3) = 3.0;
	vget(x, 4) = 0.0; vget(y, 4) = 4.0;
	vget(x, 5) = 1.0; vget(y, 5) = 5.0;
	
	// Print vectors
	print_vector(&x);
	print_vector(&y);
	
	// Add/ Subtract / Multiply vectors
	vector zsum = vector_add(&x, &y); print_vector(&zsum);
	vector zdiff = vector_sub(&x, &y); print_vector(&zdiff);
	double zdot = vector_dot_mult(&x, &y); print_scalar(&zdot);
	
	
	// Matrix vector multiply
	vector Ax = matrix_vector_mult(&A, &x);
	print_vector(&Ax);
	
	// Linear solve via Gaussian elimination
	vector soln = solve(&A, &y);
	print_vector(&soln);
}
```

## Finding Eigenvalues
*Recall*: Real matrices, $A\in\mathbb{R}^{n\times n}$ that are **symmetric**
$$A=A^T$$
only have **real eigenvalues**.
*Proof*: Assume $A$ has a complex eigenvalue, $\lambda$, and the corresponding eigenvector, $\vec{v}$, such that
$$A\mathbf{v}=\lambda \mathbf{v}$$
Take the conjugate of both sides
$$z=x+iy \ \Longrightarrow \ \bar{z}=x-iy$$
where $i=\sqrt{-1}$. Then
$$A \bar{\mathbf{v}} = \bar{\lambda} \bar{\mathbf{v}}$$
Multiply the two statements by $\bar{\mathbf{v}}^T$ and $\mathbf{v}^T$ respectively
$$
\begin{align}
\mathbf{\bar{v}}^TA\mathbf{v} = \lambda\mathbf{\bar{v}}^T\mathbf{v} \qquad&|\qquad \mathbf{v}^T A \mathbf{\bar{v}}=\bar{\lambda}\mathbf{v}^T \mathbf{\bar{v}}\\
\implies\mathbf{v}^T A \mathbf{\bar{v}}=\lambda\mathbf{\bar{v}}^T\mathbf{v} \qquad&|\qquad \mathbf{v}^TA\mathbf{\bar{v}}=\bar{\lambda}\mathbf{\bar{v}}^T\mathbf{v}
\end{align}
$$
So $0=(\lambda-\bar{\lambda}) \lVert \mathbf{v}\rVert^2$, but since $\lVert\mathbf{v}\rVert>0$
$$\implies\lambda=\bar{\lambda}\implies \lambda \text{ is real}$$

**Rayleigh Quotient**
*Problem*: Given a vector $\mathbf{x}\in \mathbb{R}^n$ and a real symmetric matrix $A\in\mathbb{R}^{n\times n}$, find a real number $\hat{\alpha}\in\mathbb{R}$ such that
$$\lVert A\mathbf{x}-\hat{\alpha}\mathbf{x}\rVert=\min_{\alpha\in\mathbb{R}^n}\lVert A\mathbf{x}-\alpha\mathbf{x}\rVert$$
*Solution*: ^3aa5f4
$$
\begin{align}
\lVert A\mathbf{x}-\alpha \mathbf{x}\rVert^2 &= (A\mathbf{x}-\alpha \mathbf{x})^T(A\mathbf{x}-\alpha \mathbf{x}) \\
&= (\mathbf{x}^T A-\alpha \mathbf{x}^T)(A \mathbf{x}-\alpha \mathbf{x}) \\
&= \mathbf{x}^T A^2 \mathbf{x}-2\alpha \mathbf{x}^TA\mathbf{x}+\alpha^2\mathbf{x}^T\mathbf{x}
\end{align}
$$
which is a concave up quadratic function, so there's a unique global min where $\frac{d}{d\alpha}=0$.
$$\frac{d}{d\alpha}(\mathbf{x}^T A^2 \mathbf{x}-2\alpha \mathbf{x}^TA\mathbf{x}+\alpha^2\mathbf{x}^T\mathbf{x})=0 \implies 2(\alpha \mathbf{x}^T\mathbf{x}-\mathbf{x}^TA\mathbf{x})=0$$
Thus
$$\hat{\alpha}=R_{A}(\mathbf{x})=\frac{\mathbf{x}^Ta\mathbf{x}}{\mathbf{x}^T\mathbf{x}}$$
which gives the **Rayleigh quotient**.
If $\mathbf{v}$ is an eigenvector of $A$, then
$$R_{A}(\mathbf{v}) = \frac{\mathbf{v}^T A \mathbf{v}}{\mathbf{v}^T\mathbf{v}} = \frac{\mathbf{v}^T\lambda\mathbf{v}}{\mathbf{v}^T\mathbf{v}} = \lambda\left( \frac{\mathbf{v}^T\mathbf{v}}{\mathbf{v}^T\mathbf{v}} \right) =\lambda$$

We can estimate the largest eigenvalue by assuming
$$|\lambda_{1}| > |\lambda_{2}| > |\lambda_{3}| > \cdots > |\lambda_{n}|$$
and guess
$$\mathbf{w}^{(0)}=\sum_{j=1}^{n}\alpha_{j}\mathbf{v}_{j}$$
where $\mathbf{v}_{j}$ for $j=1,2,\dots,n$ are the $n$ linearly independent eigenvectors of $A$. How do we improve this guess?
$$
\begin{align}
\mathbf{w}^{(1)} &= A\mathbf{w}^{(0)} = \sum_{j=1}^{n}\alpha_{j}A\mathbf{v}_{j} = \sum_{j=1}^{n}\alpha_{j}\lambda_{j}\mathbf{v}_{j} \\
\mathbf{w}^{(2)} &= A\mathbf{w}^{(1)} = A^2\mathbf{w}^{(0)} = \sum_{j=1}^{n}\alpha_{j}A^2\mathbf{v}_{j} = \sum_{j=1}^{n}\alpha_{j}\lambda_{j}^2\mathbf{v}_{j} \\
\mathbf{w}^{(k)} &= A\mathbf{w}^{(k-1)} = A^k\mathbf{w}^{(0)} = \sum_{j=1}^{n}\alpha_{j}A^k\mathbf{v}_{j} = \sum_{j=1}^{n}\alpha_{j}\lambda_{j}^k\mathbf{v}_{j} \\
\therefore\ \lambda_{1}&\approx R_{A}(\mathbf{w}^{k})
\end{align}
$$
Which gives us the **power iteration algorithm**:
INPUT: $\mathbf{v}^{(0)}\in\mathbb{R}^n$, `TOL`, `MaxIters`, $A\in\mathbb{R}^{n\times n}$ (real and symmetric)
OUTPUT: $\lambda^{(k)}$ (approximation to $\lambda_{1}$ after $k$ iterations) ^bc524e
$$
\begin{align}
&\mathbf{v}^{(0)}=\frac{\mathbf{v}^{(0)}}{\lVert \mathbf{v}^{(0)}\rVert} \quad \text{and}\quad\lambda^{(0)}=\left[\mathbf{v}^{(0)}\right]^TA\mathbf{v}^{(0)}\\
&\text{mstop}=0 \quad \text{and}\quad k=0 \\
&\text{while} \quad\text{mstop}==0 \quad\text{ do} \\
&\qquad k=k+1 \\
&\qquad \mathbf{w}=A\mathbf{v}^{(k-1)},\ \mathbf{v}^{(k)}=\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert},\ \text{and } \lambda^{(k)}=\left[\mathbf{v}^{(k)}\right]^TA\mathbf{v}^{(k)} \\
&\qquad \text{if}\quad |\lambda^{(k)}-\lambda^{(k-1)}|<\text{TOL} \quad\text{or}\quad k==\text{MaxIters} \quad\text{then} \\
&\qquad\qquad \text{mstop}=1 \\
&\qquad\text{end if} \\
&\text{end while}
\end{align}
$$
## Lab Assignment
Produce a source program for Gaussian elimination with partial pivoting and back substitution for solving a linear system $Ax=b$. And apply for function for the following system:
- generate a sub-triangular matrix $L$ with diagonals=1, and others being random numbers between 0 and 1, compute $A=LL^T$. Say the size of $A$ is $N\times N$.
- generate a random vector of $b$ of length $N$ with entries between 0 and 1.
- solve $Ax=b$
Submit both codes and screenshots.