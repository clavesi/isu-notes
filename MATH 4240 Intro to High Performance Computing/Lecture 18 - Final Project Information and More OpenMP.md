---
tags:
  - Notes
  - MATH4240
---
# Final Project Information and More OpenMP
## Final Project Information
Final project is 50% of final grade. It consists of 4 parts
- Project proposal
	- Due on Sunday, November 9th
	- Counts as 10 points on final project score
	- No more than 2-pages long
	- Explain what problem your code is attempting to solve
	- State what language(s) you will use in the implementation
	- Explain what parts of the code will be parallelized (give ample explanation in this part)
	- Will you attempt shared memory (OpenMP) or distributed memory (MPI) parallelization? Explain this with ample detail
	- Key idea is to pick a project that will be beneficial to your work or something interesting to you/
- Computer code
	- Must be written by you
	- Will hopefully be relevant to your research and/or research interests
	- Can be written in Python, C, C++, or Fortran
	- Must be parallelized in some fashion (either OpenMP or MPI)
	- Final version of code must be run on the HPC-Class cluster (of course initial writing and debugging can be done on any machine)
	- Must show some sort of speed-up by increasing the number of CPUs/cores
- Presentation given in-class at the end of the semester (~15 minutes)
- A short writeup
	- No more than 5 pages with 11-point font and standard margins
	- Includes a short project abstract (aka quick summary)
	- Includes a short description of your code
	- Includes a results section that shows what your code produces and how the code performs with different number of processors/cores

Grade
- 0–10 points: Clearly stated and explained project proposal
- 0–10 points: Does the code produce results in serial?
- Implementation
	- 0–20 points: OpenMP implementation with some speed-up?
	- 0–40 points: MPI implementation with some speed-up?
-  0–20 points: Presentation clarity (problem statement, how to parallelize, show code snippet(s), show results in parallel)
-  0–20 points: Final write-up clarity (problem statement, how to parallelize, show code snippet(s), show results in parallel)

OpenMP code: 0–80 points
MPI code: 0–100 points
## More OpenMP
![[trapezoidalrule.png]]
Consider the integral:
$$I(a,b)=\int_{a}^b f(x)dx=\sum_{i=1}^{N}\int_{x_{i-1}}^{x_{i}}f(x)dx=\sum_{i=1}^{N}I(x_{i-1},x)$$
Let $x_{i}=a+ih$ where $h=\frac{b-a}{N}$ is the grid spacing.
On each sub-interval $[x_{i-1},x]$ we make the following approximation:
$$I(x_{i-1},x_{i})=\int_{x_{i-1}}^{x_{i}}f(x)dx \approx \int_{x_{i-1}}^{x_{i}}\left[ f (x_{i-1})\left( \frac{x_{i}-x}{h} \right) + f(x_{i}) \left(\frac{x-x_{i-1}}{h}\right) \right]dx$$

Let $$
\begin{align}
s=\left( \frac{x_{i}-x}{h} \right) &\implies ds=-\frac{1}{h}dx \\
x=x_{i} & \implies s=1 \\
x=x_{i-1} & \implies s=0
\end{align}
$$
Then
$$
f(x_{i})\int_{x_{i-1}}^{x_{i}}\left( \frac{x-x_{i-1}}{h} \right)dx = hf(x_{i})\int_{0}^{1}sds=\frac{h}{2}f(x_{i})
$$

which means the *composite trapezoidal rule*:
$$
\begin{align}
I(a,b)&= \int_{a}^{b}f(x)dx=\sum_{i=1}^{N}\int_{x_{i-1}}^{x_{i}}f(x)dx=\sum_{i=1}^{N}I(x_{i-1},x_{i}) \\
I(a,b) &\approx T_{N} \coloneqq \frac{h}{2}\sum_{i=1}^{N}[f(x_{i-1})+f(x_{i})] \\
I(a,b) &\approx T_{N} \coloneqq h\left[ \frac{f(x_{0})+f(x_{N})}{2} + \sum_{i=1}^{N-1}(f(x_{i})) \right]
\end{align}
$$
With the *error term*
$$|I(a,b)-T_{N}|= \frac{(b-a)}{12}h^{2}|f''(\mu_{N})|\quad \text{where}\quad a<\mu_{N}<b$$
If we double $N$, then $h=\frac{b-a}{N}$ is cut in half and the error is cut by 4
$$
\frac{\lvert I(a,b)-T_{N}\rvert}{\lvert I(a,b)-T_{2N} \rvert} = \frac{h^2\lvert f''(\mu_{N})\rvert}{\left( \frac{h}{2} \right)^2\lvert f''(\mu_{2N}) \rvert}=4\frac{|f''(\mu_{N})|}{|f''(\mu_{2N})|} \approx 4
$$

### Code
#### Serial
```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

int main(int argc, char const *argv[])
{
    void usage(const char *prog_name);
    double CompTrap(const double a, const double b, const int N);

    if (argc != 2)
    {
        usage(argv[0]);
    }
    const int N = strtol(argv[1], NULL, 10);
    if (N < 1)
    {
        usage(argv[0]);
    }

    const double a = 0.0;
    const double b = 1.0;
    double T = CompTrap(a, b, N);
    const double Iex = exp(1.0);
    const double err = fabs(T - Iex);

    printf("\n N = %i, T = %23.15e, err = %12.5e\n", N, T, err);

    return 0;
}

void usage(const char *prog_name)
{
    fprintf(stderr, "usage: %s <num_intervals >\n", prog_name);
    fprintf(stderr, " num_intervals should be positive \n");
    exit(1);
}

double CompTrap(const double a, const double b, const int N)
{
    double func(const double x);
    double h = (b - a) / ((double)N);
    double T = 0.5 * (func(a) + func(b));
    double x = a;

    for (int i = 1; i < N; i++)
    {
        x += h;
        T += func(x);
    }

    return h * T;
}

double func(const double x)
{
    return (1.0 + exp(x));
}
```
#### Parallel v1
```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#ifdef _OPENMP
#include <omp.h>
#endif

int main(int argc, char const *argv[])
{
    void usage(const char *prog_name);
    void CompTrap(const double a, const double b, const int N, double *T_global);

    if (argc != 3)
    {
        usage(argv[0]);
    }
    const int thread_count = strtol(argv[1], NULL, 10);
    const int N = strtol(argv[2], NULL, 10);
    if (thread_count < 1 || N < 1 || N % thread_count != 0)
    {
        usage(argv[0]);
    }

    const double a = 0.0;
    const double b = 1.0;
    double T = 0.0;

    const double time1 = omp_get_wtime();

#pragma omp parallel num_threads(thread_count)
    CompTrap(a, b, N, &T);

    const double time2 = omp_get_wtime();

    double Iex = exp(1.0);
    double err = fabs(T - Iex);

    printf("\n N = %i, T = %23.15e, err = %12.5e\n", N, T, err);
    printf(" time = %12.5e\n", time2 - time1);

    return 0;
}

void usage(const char *prog_name)
{
    fprintf(stderr, "usage: %s <num_threads> <num_intervals>\n", prog_name);
    fprintf(stderr, " num_threads should be positive \n");
    fprintf(stderr, " num_intervals should be positive \n");
    fprintf(stderr, " mod(num_intervals, num_threads) should be 0\n");
    exit(1);
}

void CompTrap(const double a, const double b, const int N, double *T_global)
{
#ifdef _OPENMP
    const int my_rank = omp_get_thread_num();
    const int thread_count = omp_get_num_threads();
#else
    const int my_rank = 0;
    const int thread_count = 1;
#endif

    double func(const double x);
    double h = (b - a) / ((double)N);

    double local_N = N / thread_count;
    double local_a = a + my_rank * local_N * h;
    double local_b = local_a + local_N * h;

    double T_local = 0.5 * (func(local_a) + func(local_b));
    double x = local_a;

    for (int i = 1; i < local_N; i++)
    {
        x += h;
        T_local += func(x);
    }

#pragma omp critical
    *T_global += h * T_local;
}

double func(const double x)
{
    return (1.0 + exp(x));
+}
```
#### Parallel v2
```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#ifdef _OPENMP
#include <omp.h>
#endif

int main(int argc, char const *argv[])
{
    void usage(const char *prog_name);
    double LocalCompTrap(const double a, const double b, const int N);

    if (argc != 3)
    {
        usage(argv[0]);
    }
    const int thread_count = strtol(argv[1], NULL, 10);
    const int N = strtol(argv[2], NULL, 10);
    if (thread_count < 1 || N < 1 || N % thread_count != 0)
    {
        usage(argv[0]);
    }

    const double a = 0.0;
    const double b = 1.0;
    double T = 0.0;

    const double time1 = omp_get_wtime();

#pragma omp parallel num_threads(thread_count)
    {
        double T_local = LocalCompTrap(a, b, N);
#pragma omp critical
        T += T_local;
    }

    const double time2 = omp_get_wtime();

    double Iex = exp(1.0);
    double err = fabs(T - Iex);

    printf("\n N = %i, T = %23.15e, err = %12.5e\n", N, T, err);
    printf(" time = %12.5e\n", time2 - time1);

    return 0;
}

void usage(const char *prog_name)
{
    fprintf(stderr, "usage: %s <num_threads> <num_intervals>\n", prog_name);
    fprintf(stderr, " num_threads should be positive \n");
    fprintf(stderr, " num_intervals should be positive \n");
    fprintf(stderr, " mod(num_intervals, num_threads) should be 0\n");
    exit(1);
}

double LocalCompTrap(const double a, const double b, const int N)
{
#ifdef _OPENMP
    const int my_rank = omp_get_thread_num();
    const int thread_count = omp_get_num_threads();
#else
    const int my_rank = 0;
    const int thread_count = 1;
#endif

    double func(const double x);
    double h = (b - a) / ((double)N);

    double local_N = N / thread_count;
    double local_a = a + my_rank * local_N * h;
    double local_b = local_a + local_N * h;

    double T_local = 0.5 * (func(local_a) + func(local_b));
    double x = local_a;
  
    for (int i = 1; i < local_N; i++)
    {
        x += h;
        T_local += func(x);
    }

    return h * T_local;
}

double func(const double x)
{
    return (1.0 + exp(x));
}
```
#### Parallel v3
```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#ifdef _OPENMP
#include <omp.h>
#endif

int main(int argc, char const *argv[])
{
    void usage(const char *prog_name);
    double LocalCompTrap(const double a, const double b, const int N);

    if (argc != 3)
    {
        usage(argv[0]);
    }
    const int thread_count = strtol(argv[1], NULL, 10);
    const int N = strtol(argv[2], NULL, 10);
    if (thread_count < 1 || N < 1 || N % thread_count != 0)
    {
        usage(argv[0]);
    }

    const double a = 0.0;
    const double b = 1.0;
    double T = 0.0;
    const double time1 = omp_get_wtime();

#pragma omp parallel num_threads(thread_count) reduction(+ : T)
    T += LocalCompTrap(a, b, N);

    const double time2 = omp_get_wtime();

    double Iex = exp(1.0);
    double err = fabs(T - Iex);

    printf("\n N = %i, T = %23.15e, err = %12.5e\n", N, T, err);
    printf(" time = %12.5e\n", time2 - time1);

    return 0;
}

void usage(const char *prog_name)
{
    fprintf(stderr, "usage: %s <num_threads> <num_intervals>\n", prog_name);
    fprintf(stderr, " num_threads should be positive \n");
    fprintf(stderr, " num_intervals should be positive \n");
    fprintf(stderr, " mod(num_intervals, num_threads) should be 0\n");
    exit(1);
}

double LocalCompTrap(const double a, const double b, const int N)
{
#ifdef _OPENMP
    const int my_rank = omp_get_thread_num();
    const int thread_count = omp_get_num_threads();
#else
    const int my_rank = 0;
    const int thread_count = 1;
#endif

    double func(const double x);
    double h = (b - a) / ((double)N);

    double local_N = N / thread_count;
    double local_a = a + my_rank * local_N * h;
    double local_b = local_a + local_N * h;

    double T_local = 0.5 * (func(local_a) + func(local_b));
    double x = local_a;

    for (int i = 1; i < local_N; i++)
    {
        x += h;
        T_local += func(x);
    }

    return h * T_local;
}

double func(const double x)
{
    return (1.0 + exp(x));
}
```
#### Parallel v4
```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#ifdef _OPENMP
#include <omp.h>
#endif

int main(int argc, char const *argv[])
{
    void usage(const char *prog_name);
    double CompTrap(const double a, const double b, const int N, const int thread_count);

    if (argc != 3)
    {
        usage(argv[0]);
    }
    const int thread_count = strtol(argv[1], NULL, 10);
    const int N = strtol(argv[2], NULL, 10);
    if (thread_count < 1 || N < 1 || N % thread_count != 0)
    {
        usage(argv[0]);
    }

    const double a = 0.0;
    const double b = 1.0;
    const double time1 = omp_get_wtime();
    double T = CompTrap(a, b, N, thread_count);
    const double time2 = omp_get_wtime();

    double Iex = exp(1.0);
    double err = fabs(T - Iex);

    printf("\n N = %i, T = %23.15e, err = %12.5e\n", N, T, err);
    printf(" time = %12.5e\n", time2 - time1);

    return 0;
}

void usage(const char *prog_name)
{
    fprintf(stderr, "usage: %s <num_threads> <num_intervals>\n", prog_name);
    fprintf(stderr, " num_threads should be positive \n");
    fprintf(stderr, " num_intervals should be positive \n");
    fprintf(stderr, " mod(num_intervals, num_threads) should be 0\n");
    exit(1);
}

double CompTrap(const double a, const double b, const int N, const int thread_count)
{
    double func(const double x);
    double h = (b - a) / ((double)N);

    double T = 0.5 * (func(a) + func(b));
#pragma omp parallel for num_threads(thread_count) reduction(+ : T)
    for (int i = 1; i < N; i++)
    {
        T += func(a + i * h);
    }

    return h * T;
}

double func(const double x)
{
    return (1.0 + exp(x));
}
```
## Lab Assignment
Develop source codes (with OpenMP) for computing matrix vector product $(\mathbf{w}=A\mathbf{v})$ for the following matrix and vector where $A$ is a matrix of size $N\times K$. and $\mathbf{v}$ is the $K\times 1$ vector:
$$
A=[a_{ij}],\ a_{ij}=\frac{1}{i+j-1}, \ i=1,\dots,N,\ j=1,\dots, K
$$
$$
v_{i} = \frac{1}{i},\ i=1,\dots,K
$$
That is, for $i=1,\dots,N$
$$\mathbf{w}(i)=\sum_{j=1}^{N} \frac{1}{i+j-1}\cdot \frac{1}{j}$$
Run the codes on HPC-Class cluster with $N=100000, K=200$ (or even larger as you please), show results with respect to different number of threads to observe the reduction of wall time.

Submit both codes and screenshots.

DO NOT construct the matrix explicitly (it will take a lot of memory)!!!

(other student: "Basically do what he does in the slides but with multiplying a 100000x200 matrix instead of integrals. Do it in serial (no parallel), then in fine-grain, then in coarse-grain. Note the time it takes for each one")