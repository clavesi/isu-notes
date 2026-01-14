---
tags:
  - Notes
  - MATH4240
---
# Conjugate Gradient Method
## Review: FDM & Simple Iteration Schemes
Just the last bits of [[Lecture 23 - Some MPI Examples|last lecture]].
## Conjugate Gradient Method
### Descent Methods
Consider the function $\phi : \mathbb{R}^N \mapsto \mathbb{R}$ defined by
$$\phi(\vec{u}) = \frac{1}{2}\vec{u}^TA \vec{u}- \vec{b}^T \vec{u}$$
where $A \in \mathbb{R}^{N\times N}$ is **symmetric positive definite** and $\vec{u}, \vec{b}\in\mathbb{R}^n$.

Because $A\in\mathbb{R}^{N\times N}$ is symmetric positive definite:
1. $\phi$ is a convex quadratic function of $\vec{u}$
$$\lim_{ \lVert \vec{u}\rVert \to \infty } \phi(\vec{u}) = \infty $$
2. $\phi$ has a *unique global minimizer*, $\vec{u}^\ast\in\mathbb{R}^N$, that satisfies
$$A \vec{u}^\ast=\vec{b}$$
Strategy: (1D descent methods)
Start with initial guess, $\vec{u}^{(0)}$, then generate the sequence
$$\left\{\vec{u}^{(k)} \right\}_{k=0}$$
by choosing a **search direction**, $\vec{d}^{(k)}$, and picking a **step size**, $\alpha^{(k)}$, such that
$$\vec{u}^{(k+1)}=\vec{u}^{(k)}-\alpha^{(k)} \vec{d}^{(k)}$$
where $\alpha^{(k)}$ is chosen to minimize
$$\phi\left(\vec{u}^{(k)} - \alpha^{(k)}\vec{d}^{(k)} \right)$$
with respect to $\alpha^{(k)}$ (i.e. a 1D optimization problem).
#### Approach #1: Steepest Descent
From multivariable calculus, we know that at any given point $\vec{u}^{(k)}$ on the surface of $\phi$, the direction of steepest descent is $\nabla \phi(\vec{u}^{(k)})$.
Note that
$$\nabla \phi(\vec{u}^{(k)}) = A \vec{u}^{(k)}-\vec{b}=-\vec{r}^{(k)} \qquad\text{[residual]}$$
To find step size:
$$\alpha^{(k)}=\underset{\alpha\in\mathbb{R}}{\mathrm{argmin}}\left[\phi\left(\vec{u}^{(k)}+\alpha \vec{r}^{(k)}\right)\right]
$$
Calculus 1 problem:
$$
\begin{align}
\phi(\vec{u}+\alpha \vec{r}) = \left[ \frac{1}{2}\vec{u}^\top A \vec{u} - \vec{b}^\top \vec{u} \right] &+ \alpha \left[\vec{r}^\top A \vec{u} - \vec{r}^\top \vec{b}\right] + \frac{1}{2}\alpha^2\left[\vec{r}^\top A \vec{r} \right] \\
\frac{\partial}{\partial \alpha}\phi(\vec{u}+\alpha \vec{r}) = 0\qquad &\implies \qquad\alpha\left[\vec{r}^\top A \vec{r} \right] = \left[\vec{r}^\top A \vec{u} - \vec{r}^\top \vec{b} \right] = \vec{r}^\top \vec{r} \\
\therefore \alpha = \frac{\vec{r}^\top \vec{r}}{\vec{r}^\top A \vec{r}}\qquad &\implies\qquad \alpha^{(k)} = \frac{\left[\vec{r}^{(k)}\right]^\top \vec{r}^{(k)}}{\left[\vec{r}^{(k)}\right]^\top A \vec{r}^{(k)}}
\end{align}
$$

INPUT: $A, \vec{b}, \vec{u}, \text{MaxIters}, \text{TOL}$
OUTPUT: $\vec{u}$ (approximation to $\vec{u}^\ast$, where $A \vec{u}^\ast=\vec{b}$)
```
k = 0
mstop = 0
r = b - Prod(A,u)
delta = Dot(r,r)
while (mstop == 0)
	k = k+1
	w = Prod(A,r)
	alpha = delta / Dot(r,w)
	u = u + alpha*r
	r = r -alpha*w
	delta = Dot(r,r)
	if (sqrt(delta) <= TOL or k==MaxIters)
		mstop = 1
	end
end
```

![[steepdestdescent.png]]
**NOTE**: Steepest descent is not the most efficient descent method. For a $2\times 2$ matrix, it takes several iterations in general. However, there exists an approach that guarantees that for ***ANY*** initial guess, the exact solution will be found in no more than 2 iterations.
#### Approach #2: Conjugate Gradient
Key idea: at each step, pick search direction, $\vec{d}^{(k)}$, so that $\vec{d}^{(k-1)}$ and $\vec{d}^{(k)}$ are $A$-orthogonal:
$$
\left[\vec{d}^{(k-1)}\right]^\top A \vec{d}^{(k)} = 0
$$
Take the following search direction:
$$\vec{d}^{(k)}=-\vec{r}^{(k)}+\beta^{(k)}\vec{d}^{(k-1)}$$
where $\beta^{(k)}$ is chosen so that $\vec{d}^{(k-1)}$ and $\vec{d}^{(k)}$ are $A$-orthogonal.
$$
\begin{align}
A \vec{d}^{(k)} &= - A \vec{r}^{(k)} + \beta^{(k)}A \vec{d}^{(k-1)} \\
\left[\vec{d}^{(k-1)}\right]^\top A \vec{d}^{(k)} &= \left[\vec{d}^{(k-1)}\right]^\top A \vec{r}^{(k)} + \beta^{(k)}\left[\vec{d}^{(k-1)}\right]^\top A \vec{d}^{(k-1)} \\
&= \left[\vec{d}^{(k-1)}\right]^\top A \vec{r}^{(k)} + \beta^{(k)}\left[\vec{d}^{(k-1)}\right]^\top A \vec{d}^{(k-1)} \\
\beta^{(k)} &= \frac{\left[\vec{d}^{(k-1)}\right]^\top A \vec{r}^{(k)}}{\left[\vec{d}^{(k-1)}\right]^\top A \vec{d}^{(k-1)}} = \frac{\left[\vec{r}^{(k)}\right]^\top A \vec{d}^{(k-1)}}{\left[\vec{d}^{(k-1)}\right]^\top A \vec{d}^{(k-1)}} = \cdots = \frac{\left[\vec{r}^{(k)}\right]^\top \vec{r}^{(k)}}{\left[\vec{r}^{(k-1)}\right]^\top \vec{r}^{(k-1)}} 
\end{align}
$$
*Optimal size size*:
$$
\alpha^{(k)} = \underset{\alpha\in\mathbb{R}}{\mathrm{argmin}}\left[\phi\left( \vec{u}^{(k)}+\alpha \left( \vec{r}^{(k)}-\beta \vec{d}^{(k-1)} \right) \right) \right] = -\frac{\left[\vec{r}^{(k)}\right]^\top \vec{r}^{(k)}}{\left[\vec{d}^{(k)}\right]^\top A \vec{d}^{(k)}} 
$$
*Theorem*: $A\in\mathbb{R}^{N\times N}$ is symmetric positive definite
1. Converges in $N$ steps to exact solution $\vec{u}^\ast$ of $A \vec{u}^\ast=\vec{b}$
2. Converges to $\lVert \vec{r}\rVert<\epsilon$ in $\mathcal{O}\left(\sqrt{ \operatorname{cond}(A) }\right)$ iterations
For *Poisson equation* in ***ANY*** dimension (where $m$ is # of points in each dim):
$$\operatorname{cond}(A)=\mathcal{O}(h^{-2})=\mathcal{O}(m^2) \implies \mathcal{O}(m) \text{ iterations}$$
Therefore, total FLOP count in any dimension is $\mathcal{O}(m^{d+1})$.
With some more work (i.e. a preconditioner) can get this to $\mathcal{O}(m^{d+\frac{1}{2}})$.

INPUT: $A, \vec{b}, \vec{u}, \text{MaxIters}, \text{TOL}$
OUTPUT: $\vec{u}$ (approximation to $\vec{u}^\ast$, where $A \vec{u}^\ast=\vec{b}$)
```
k = 0
mstop = 0
r = b - Prod(A,u)
d = -r
delta = Dot(r,r)
while (mstop == 0)
	k = k+1
	w = Prod(A,d)
	alpha = -delta / Dot(r,w)
	u = u + alpha*d
	r = r -alpha*w
	delta_old = delta
	delta = Dot(r,r)
	if (sqrt(delta) <= TOL or k==MaxIters)
		mstop = 1
	else
		beta = delta/delta_old
		d = -r + beta*d
	end
end
```
##### 1D Conjugate Gradient
Which translates to the C code
```c
#include <stdlib.h>
#include <stdio.h>
#include <math.h>
#include "vector.h"

void usage(char* progname);
void WriteSoln(const double alpha, const double beta, const vector* x, const vector* U, const int NumIters, const char* filename);
int ConjugateGradient(const int MaxIters, const double TOL, const vector* rhs, vector* U);
double func(const double x);
void MatMult(const vector* Uin, vector* Uout);

int main(int argc, const* argv[])
{
    // Input the number of grid points
    if (argc != 2)
    {
        usage(argv[0]);
    }
    const int N = strtol(argv[1], NULL, 10);
    if (N < 0) {
        usage(argv[0]);
    }
    const double h = 1.0 / ((double)(N + 1));
    const double h2 = pow(h, 2);

    // Dimension vectors
    vector U = new_vector(N);
    vector x = new_vector(N);
    vector rhs = new_vector(N);
    int NumIters = 0;
    const int MaxIters = 100000;
    const double TOL = 1.0e-8;

    // Boundary conditions
    const double alpha = 20.0;
    const double beta = 60.0;

    // Initial guess
    for (int i = 1; i <= N; i++)
    {
        const double xtmp = ((double)i) * h;
        vget(x, i) = xtmp;
        vget(U, i) = alpha + xtmp * (beta - alpha);
        vget(rhs, i) = h2 * func(xtmp);
    }
    vget(rhs, 1) += alpha;
    vget(rhs, N) += beta;
    WriteSoln(alpha, beta, &x, &U, NumIters, "ConjugateGradient1D_0.data");

    // Conjugate gradient
    NumIters = ConjugateGradient(MaxIters, TOL, &rhs, &U);
    WriteSoln(alpha, beta, &x, &U, NumIters, "ConjugateGradient1D_1.data");

    // Free memory
    delete_vector(&U);
    delete_vector(&x);
    delete_vector(&rhs);

    return 0;
}

int ConjugateGradient(const int MaxIters, const double TOL, const vector* rhs, vector* U)
{
    const int N = U->size;
    int NumIters = 0;
    int mflag = 0;

    vector r = new_vector(N);
    vector d = new_vector(N);
    vector Ad = new_vector(N);

    MatMult(U, &r);
    double delta = 0.0;
    for (int i = 1; i <= N; i++)
    {
        vget(r, i) = vgetp(rhs, i) - vget(r, i);
        vget(d, i) = vget(r, i);
        delta += pow(vget(r, i), 2);
    }
    if (sqrt(delta) < TOL)
    {
        mflag = 1;
    }

    FILE* file = fopen("residual.data", "w");
    fprintf(file, "%24.15e\n", sqrt(delta));

    while (mflag == 0) {
        NumIters++;
        MatMult(&d, &Ad);
        double alpha = delta / dot_prod(&d, &Ad);

        double delta_old = delta;
        delta = 0.0;
        for (int i = 1; i <= N; i++)
        {
            vgetp(U, i) += alpha * vget(d, i);
            vget(r, i) -= alpha * vget(Ad, i);
            delta += pow(vget(r, i), 2);
        }
        fprintf(file, "%24.15e\n", sqrt(delta));
        if (sqrt(delta) < TOL || NumIters == MaxIters)
        {
            mflag = 1;
        }
        else
        {
            double beta = delta / delta_old;
            for (int i = 1; i <= N; i++)
            {
                vget(d, i) = vget(r, i) + beta * vget(d, i);
            }
        }
    }

    printf("\n");
    printf(" |----------------------------\n");
    printf(" | Conjugate Gradient Results :\n");
    printf(" |----------------------------\n");
    printf(" | MaxIters = %i\n", MaxIters);
    printf(" | TOL = %e\n", TOL);
    printf(" | NumIters = %i\n", NumIters);
    printf(" | residual = %e\n", sqrt(delta));
    printf(" |----------------------------\n");
    printf("\n");

    delete_vector(&r);
    delete_vector(&d);
    delete_vector(&Ad);
    fclose(file);

    return NumIters;
}

void MatMult(const vector* Uold, vector* U)
{
    const int N = Uold->size;

    vgetp(U, 1) = 2.0 * vgetp(Uold, 1) - vgetp(Uold, 2);
    for (int i = 2; i <= N - 1; i++)
    {
        vgetp(U, i) = -vgetp(Uold, i - 1) + 2.0 * vgetp(Uold, i) - vgetp(Uold, i + 1);
    }
    vgetp(U, N) = -vgetp(Uold, N - 1) + 2.0 * vgetp(Uold, N);
}
```

Running it
```shell
> main.exe 49
> python plot_soln.py
```
![[cg0iter.png]]
![[cg49iter.png]]
![[cgresidual.png]]
##### 2D Conjugate Gradient
Which translates to the C code
```c
#include <stdlib.h>
#include <stdio.h>
#include <math.h>
#include "matrix.h"

void usage(char* progname);
void WriteSoln(const matrix* x, const matrix* y, const matrix* U, const int NumIters, const char* filename);
int ConjugateGradient(const int MaxIters, const double TOL, const matrix* rhs, matrix* U);
void Add_BCs_to_RHS(const matrix* x, const matrix* y, matrix* rhs);
double func(const double x, const double y);
void MatMult(const matrix* Uin, matrix* Uout);

int main(int argc, const* argv[])
{
    // Input the number of grid points
    if (argc != 2)
    {
        usage(argv[0]);
    }
    const int N = strtol(argv[1], NULL, 10);
    if (N < 0) {
        usage(argv[0]);
    }
    const double h = 1.0 / ((double)(N + 1));
    const double h2 = pow(h, 2);

    // Dimension vectors
    matrix U = new_matrix(N, N);
    matrix x = new_matrix(N, N);
    matrix y = new_matrix(N, N);
    matrix rhs = new_matrix(N, N);
    int NumIters = 0;
    const int MaxIters = 100000;
    const double TOL = 1.0e-8;

    // Boundary conditions
    const double alpha = 20.0;
    const double beta = 60.0;

    // Initial guess
    for (int i = 1; i <= N; i++)
    {
        for (int j = 1; j <= N; j++)
        {
            const double xtmp = ((double)i) * h;
            const double ytmp = ((double)j) * h;
            mget(x, i, j) = xtmp;
            mget(y, i, j) = ytmp;
            mget(U, i, j) = 0.0;
            mget(rhs, i, j) = h2 * func(xtmp, ytmp);
        }
    }
    Add_BCs_to_RHS(&x, &y, &rhs);
    WriteSoln(&x, &y, &U, NumIters, "ConjugateGradient2D_0.data");

    // Conjugate gradient
    NumIters = ConjugateGradient(MaxIters, TOL, &rhs, &U);
    WriteSoln(&x, &y, &U, NumIters, "ConjugateGradient2D_1.data");

    // Free memory
    delete_matrix(&U);
    delete_matrix(&x);
    delete_matrix(&y);
    delete_matrix(&rhs);

    return 0;
}

int ConjugateGradient(const int MaxIters, const double TOL, const matrix* rhs, matrix* U)
{
    const int N = U->rows;
    int NumIters = 0;
    int mflag = 0;

    matrix r = new_matrix(N, N);
    matrix d = new_matrix(N, N);
    matrix Ad = new_matrix(N, N);

    MatMult(U, &r);
    double delta = 0.0;
    for (int i = 1; i <= N; i++)
    {
        for (int j = 1; j <= N; j++)
        {
            mget(r, i, j) = mgetp(rhs, i, j) - mget(r, i, j);
            mget(d, i, j) = mget(r, i, j);
            delta += pow(mget(r, i, j), 2);
        }
    }
    if (sqrt(delta) < TOL)
    {
        mflag = 1;
    }

    FILE* file = fopen("residual.data", "w");
    fprintf(file, "%24.15e\n", sqrt(delta));

    while (mflag == 0) {
        NumIters++;
        MatMult(&d, &Ad);
        double alpha = delta / dot_prod(&d, &Ad);

        double delta_old = delta;
        delta = 0.0;
        for (int i = 1; i <= N; i++)
        {
            for (int j = 1; j <= N; j++)
            {
                mgetp(U, i, j) += alpha * mget(d, i, j);
                mget(r, i, j) -= alpha * mget(Ad, i, j);
                delta += pow(mget(r, i, j), 2);
            }
        }
        fprintf(file, "%24.15e\n", sqrt(delta));
        if (sqrt(delta) < TOL || NumIters == MaxIters)
        {
            mflag = 1;
        }
        else
        {
            double beta = delta / delta_old;
            for (int i = 1; i <= N; i++)
            {
                for (int j = 1; j <= N; j++)
                {
                    mget(d, i, j) = mget(r, i, j) + beta * mget(d, i, j);
                }
            }
        }
    }

    printf("\n");
    printf(" |----------------------------\n");
    printf(" | Conjugate Gradient Results :\n");
    printf(" |----------------------------\n");
    printf(" | MaxIters = %i\n", MaxIters);
    printf(" | TOL = %e\n", TOL);
    printf(" | NumIters = %i\n", NumIters);
    printf(" | residual = %e\n", sqrt(delta));
    printf(" |----------------------------\n");
    printf("\n");

    delete_matrix(&r);
    delete_matrix(&d);
    delete_matrix(&Ad);
    fclose(file);

    return NumIters;
}

void MatMult(const matrix* Uold, matrix* U)
{
    const int N = Uold->rows;
    const int Nm1 = N - 1;

    { // Left-lower corner
        const int i = 1;
        const int j = 1;
        mgetp(U, i, j) = 4.0 * mgetp(Uold, i, j)
            - mgetp(Uold, i + 1, j)
            - mgetp(Uold, i, j + 1);
    }
    { // Row-lower corner
        const int i = N;
        const int j = 1;
        mgetp(U, i, j) = 4.0 * mgetp(Uold, i, j)
            - mgetp(Uold, i - 1, j)
            - mgetp(Uold, i, j + 1);
    }
    { // Left-upper corner
        const int i = 1;
        const int j = N;
        mgetp(U, i, j) = 4.0 * mgetp(Uold, i, j)
            - mgetp(Uold, i + 1, j)
            - mgetp(Uold, i, j - 1);
    }
    { // Right-upper corner
        const int i = N;
        const int j = N;
        mgetp(U, i, j) = 4.0 * mgetp(Uold, i, j)
            - mgetp(Uold, i - 1, j)
            - mgetp(Uold, i, j - 1);
    }

    for (int j = 2; j <= Nm1; j++)
    {

        {// Left boundary
            const int i = 1;
            mgetp(U, i, j) = 4.0 * mgetp(Uold, i, j)
                - mgetp(Uold, i + 1, j)
                - mgetp(Uold, i, j + 1)
                - mgetp(Uold, i, j - 1);
        }
        { // Right boundary
            const int i = N;
            mgetp(U, i, j) = 4.0 * mgetp(Uold, i, j)
                - mgetp(Uold, i - 1, j)
                - mgetp(Uold, i, j + 1)
                - mgetp(Uold, i, j - 1);
        }
    }

    for (int i = 2; i <= Nm1; i++)
    {
        { // Bottom boundary
            const int j = 1;
            mgetp(U, i, j) = 4.0 * mgetp(Uold, i, j)
                - mgetp(Uold, i - 1, j)
                - mgetp(Uold, i + 1, j)
                - mgetp(Uold, i, j + 1);
        }
        { // Top boundary
            const int j = N;
            mgetp(U, i, j) = 4.0 * mgetp(Uold, i, j)
                - mgetp(Uold, i - 1, j)
                - mgetp(Uold, i + 1, j)
                - mgetp(Uold, i, j - 1);
        }
    }

    // All remaining interior points
    for (int i = 2; i <= Nm1; i++)
    {
        for (int j = 2; j <= Nm1; j++)
        {
            mgetp(U, i, j) = 4.0 * mgetp(Uold, i, j)
                - mgetp(Uold, i - 1, j)
                - mgetp(Uold, i + 1, j)
                - mgetp(Uold, i, j - 1)
                - mgetp(Uold, i, j + 1);
        }
    }
}
```

Running it
```shell
> main.exe 239
> python plot_soln.py
```
![[cj2d0iter.png]]
![[cj2d659iter.png]]
![[cj2d659iterlines.png]]
![[cj2dresidual.png]]
## MPI version of Conjugate Gradient for 1D Poisson
 
## Did we learn anything this semester?

## Lab Assignment
Again, just time to work on your final project.