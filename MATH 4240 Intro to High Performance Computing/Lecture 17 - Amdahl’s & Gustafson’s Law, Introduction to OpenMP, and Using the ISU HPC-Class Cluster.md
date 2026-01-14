---
tags:
  - Notes
  - MATH4240
---
# Amdahl’s & Gustafson’s Law, Introduction to OpenMP, and Using the ISU HPC-Class Cluster
## Amdahl’s & Gustafson’s Law
Typically, only part of a computation can be parallelized.

Suppose 50% of the computation is inherently sequential and the other 50% can be parallelized. How much faster could the computation potentially run on many processors?
- At most a factor of 2, no matter how many processors. The sequential part is taking 1/2 of the time and that time is still required even if the parallel part could be reduced to zero time.
Suppose 10% is sequential and the other 90% can be parallelized. Then what?
- At most a factor of 10. The sequential part takes 1/10 the time and that time is still required even if the parallel part could be reduced to zero time.

From this, we see that if $\frac{1}{\alpha}$ of the computation is inherently sequential and the other $1-\frac{1}{\alpha}$ can be parallelized, then we gain at most a factor of $\alpha$.

If $T_{S}$ is the time required on a sequential machine and we run on $P$ processors, then the time required will be (at least):
$$T_{P} = \left( \frac{1}{\alpha} \right)T_{S}+ \left( 1-\frac{1}{\alpha} \right) \frac{T_{S}}{\alpha} = \left( \frac{P+\alpha-1}{P\alpha} \right)T_{S}$$
This is **Amdahl's Law**. Then
$$T_{P} \to \left( \frac{1}{\alpha} \right)T_{S}\quad \text{as}\quad P\to \infty$$
Therefore, the *speedup* is
$$
\frac{T_{S}}{T_{P}} = \frac{P\alpha}{P+\alpha-1} = \frac{\alpha}{1+\frac{\alpha-1}{P}} \to \alpha \quad \text{as} \quad  P \to \infty
$$

Though, Amdahl's Law has a problem in that it considers only a fixed problem size. In practice, if we increase the number of processors, we also increase the problem size (roughly the amount of work that a single processor does remains constant with changing $P$).

This is where **Gustafson's Law** comes in. In the multi-processor case, time spent on 1 processor is
$$\text{sequential time}+\text{parallel time}:\quad a+b$$
If we tried to do this on a single processor (doing the same total amount of work) it would take
$$\text{sequential time} + P\cdot \text{paralel time}:\quad a+Pb$$
We define the ratio:
$$
\alpha=\frac{a}{a+b} \quad \Longrightarrow \quad 1-\alpha=\frac{b}{a+b}
$$
With the *speedup*
$$S = \frac{a + Pb}{a+b} = \alpha+P(1-\alpha)$$
Furthermore, if $\alpha\to 0$ as $P\to \infty$, then we get the optimal scaling that $S\to P$.

As an analogy:
- Amdahl's law approximately suggests:
	- Suppose a car is traveling between two cities 60 miles apart, and has already spent one hour traveling half the distance at 30 mph. No matter how fast you drive the last half, it is impossible to achieve 90 mph average before reaching the second city. Since it has already taken you 1 hour and you only have a distance of 60 miles total; going infinitely fast you would only achieve 60 mph.
- Gustafson's law approximately states:
	- Suppose a car has already been traveling for some time at less than 90mph. Given enough time and distance to travel, the car’s average speed can always eventually reach 90mph, no matter how long or how slowly it has already traveled. For example, if the car spent one hour at 30 mph, it could achieve this by driving at 120 mph for two additional hours, or at 150 mph for an hour, and so on.
### Scaling
Some algorithms *scale* better than others as the number of processor increases.

Typically, we're interested in how well algorithms work for large problems:
- Particle methods with $N$ particles
- Algorithms for solving systems of $N$ algebraic or differential equations
- Algorithms for solving PDEs on $N\times N\times N$ grid in 3D
For large $N$, there may be lots of inherent parallelism.

But this depends on many factors
- Dependencies between calculations
- Communication as well as FLOPs
- Nature of problem and algorithm chosen

There's two main types of scaling:
**Strong scaling**: How does the algorithm perform as the number of processors $P$ increases for a *fixed problem size $N$*?
- Any algorithm will eventually break down (for example when $P>N$ or Amdahl's law)
**Weak scaling**: How does the algorithm perform when the *problem size increases with the number of processors*?
- e.g. if we double the number of processors, can we solve a problem "twice as large" in the same CPU time?

What does "twice as large" mean? Depends on how the algorithm complexity scales with $N$.

For example, solving an $N\times N$ linear system with Gaussian elimination requires $O(N^3)$ FLOPs. Doubling $N$ thus requires 8 times as many operations.
- The problem is "twice as large" if we increase $N$ by a factor of $2^{1/3}\approx_{1}.28$, e.g. from $100\times 100$ to $126\times 126$
- It also may be better to count memory accesses instead.

Another example is solving a steady state heat equation with $N\times N\times N$ grid.
$$N^3\Longrightarrow \text{linear system with this many unknowns}$$
If we used Gaussian elimination (very bad idea!) we would require $\approx (N^3)^3=N^9$ FLOPs. Doubling $N$ would require $2^9=512$ times more FLOPs.
Good iterative methods can do the job in $O(N^3)\log_{2}(N)$ FLOPs or less (e.g. multi-grid).

***Recall***: Developing better algorithms is as important as better hardware!!!
## Introduction to OpenMP
**OpenMP** is the open specification for multi-processing.

It's used to create code that can run in parallel on a shared memory machine (e.g. multi-core architectures). It's an API and can be written with Fortran, C, and C++.

Some references:
- http://www.openmp.org
- http://www.openmp.org/wp/resources
- B. Chapman, G. Jost, R. van der Pas, Using OpenMP: Portable Shared Memory Parallel Programming, 2007.
- R. Chandra, L. Dagum, et. al., Parallel Programming with OpenMP, Academic Press, 2001.

The basic idea is giving the programmer explicit control of parallelization using fork-join model of parallel execution
- All OpenMP programs begin as a single process, the master thread, which executes until a parallel region construct is encountered
- **Fork**: master thread creates a team of parallel threads
- **Join**: when threads complete statements in parallel region construct, they synchronize and terminate, leaving only the master thread
![[openmpdiagram.png]]

The rule of thumb is one thread per processor (or core).

- User inserts compiler directives, telling the compiler how statements are to be executed
	- which parts are parallel
	- how to code in parallel regions to threads
	- what data is private (local) to threads
- Compiler generates explicit threaded code
- Dependencies in parallel parts require synchronization between threads
- User's job is to remove dependencies in parallel parts or use synchronization (tools exist to look for race conditions)
### Example 1
```c
#include <stdio.h>
#include <stdlib.h>
#ifdef _OPENMP
#include <omp.h>
#endif

int main() {
	void hello();
	
	printf("\n");
	
#pragma omp parallel
	hello();
	
	printf("\n");
}

void hello() {
#ifdef _OPENMP
	const int my_rank = omp_get_thread_num();
	const int actual_thread_count = omp_get_num_threads();
#else
	const int my_rank = 0;
	const int actual_thread_count = 1;
#endif
	
	printf("Hello from thread %i of %i\n", my_rank + 1, actual_thread_count);
}
```

With the Makefile
```makefile
CC = gcc

# FFLAGS = -Wall -std=c99 -Xpreprocessor -fopenmp
# LFLAGS = -lomp

LFLAGS = -lomp -L/opt/homebrew/opt/libomp/lib
FFLAGS = -Wall -std=c99 -Xpreprocessor -fopenmp -I/opt/homebrew/opt/libomp/include

OBJECTS = example1.o

main.exe: $(OBJECTS)
	$(CC) $(LFLAGS) $(OBJECTS) -o main.exe

%.o: %.c
	$(CC) $(FFLAGS) -c $<

clean:
	rm -f $(OBJECTS) *.exe
```

Then run
```shell
> ./main.exe
Hello from thread 1 of 8
Hello from thread 7 of 8
Hello from thread 4 of 8
Hello from thread 5 of 8
Hello from thread 2 of 8
Hello from thread 8 of 8
Hello from thread 6 of 8
Hello from thread 3 of 8
```
### Example 2
```c
#include <stdio.h>
#include <stdlib.h>
#ifdef _OPENMP
#include <omp.h>
#endif

int main(int argc, char* argv[]) {
	void usage(const char* prog_name);
	void hello(const int thread_count);
	
	if (argc != 2) {
		usage(argv[0]);
	}
	const int thread_count = strtol(argv[1], NULL, 10);
	if (thread_count <= 0) {
		usage(argv[0]);
	}
	
	printf("\n");
#pragma omp parallel num_threads(thread_count)
	hello(thread_count);
	printf("\n");
	
	return 0;
}

void usage(const char* prog_name)
{
	fprintf(stderr, "usage: %s <thread_count >\n", prog_name);
	fprintf(stderr, " thread_count should be positive \n");
	exit(1);
}

void hello(const int thread_count)
{
#ifdef _OPENMP
	const int my_rank = omp_get_thread_num();
	const int actual_thread_count = omp_get_num_threads();
#else
	const int my_rank = 0;
	const int actual_thread_count = 1;
#endif
	if (my_rank == 0 && thread_count != actual_thread_count)
	{
		fprintf(stderr, "Number of threads started != %i\n", thread_count);
	}
	printf(" Hello from thread %i of %i\n", my_rank + 1, actual_thread_count);
}
```

With the Makefile
```make
CC = gcc

# FFLAGS = -Wall -std=c99 -Xpreprocessor -fopenmp
# LFLAGS = -lomp

LFLAGS = -lomp -L/opt/homebrew/opt/libomp/lib
FFLAGS = -Wall -std=c99 -Xpreprocessor -fopenmp -I/opt/homebrew/opt/libomp/include

OBJECTS = example2.o

main.exe: $(OBJECTS)
	$(CC) $(LFLAGS) $(OBJECTS) -o main.exe

%.o: %.c
	$(CC) $(FFLAGS) -c $<

clean:
	rm -f $(OBJECTS) *.exe
```

Then run
```shell
> ./main.exe 5
 Hello from thread 3 of 5
 Hello from thread 1 of 5
 Hello from thread 2 of 5
 Hello from thread 4 of 5
 Hello from thread 5 of 5
```
### Example 3
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <math.h>
#ifdef _OPENMP
#include <omp.h>
#endif
#include "matrix.h"

int main(int argc, char* argv[]) {
	void usage(const char* prog_name);
	  
	if (argc != 3) {
		usage(argv[0]);
	}
	const int thread_count = strtol(argv[1], NULL, 10);
	const int N = strtol(argv[2], NULL, 10);
	if (thread_count <= 0 || N <= 0) {
		usage(argv[0]);
	}
	
	srand(time(NULL));
	vector v = new_vector(N);
	const double time1 = omp_get_wtime();
	
#pragma omp parallel for num_threads(thread_count)
	for (int i = 1; i <= N; i++) {
		const double x = ((double)(i)) / ((double)(N));
		double sum = 1.0;
		for (int k = 1; k <= 200; k++)
		{
			sum += sqrt(pow(x, k + 2) + pow(x, k + 1) + pow(x, k) + pow(x, k - 1));
		}
		vget(v, i) = sum;
	}
	
	const double time2 = omp_get_wtime();
	const double clock_time = time2 - time1;
	
	printf("With %i threads, clock_time = %11.5e (sec)\n", thread_count, clock_time);
	
	delete_vector(&v);
	return 0;
}

  

void usage(const char* prog_name)
{
	fprintf(stderr, "usage: %s <thread_count> <N>\n", prog_name);
	fprintf(stderr, " thread_count should be positive \n");
	fprintf(stderr, " N should be positive \n");
	exit(1);
}
```

With the Makefile
```make
CC = gcc

# FFLAGS = -Wall -std=c99 -Xpreprocessor -fopenmp
# LFLAGS = -lomp

LFLAGS = -lomp -L/opt/homebrew/opt/libomp/lib
FFLAGS = -Wall -std=c99 -Xpreprocessor -fopenmp -I/opt/homebrew/opt/libomp/include

OBJECTS = example3.o matrix.o

main.exe: $(OBJECTS)
	$(CC) $(LFLAGS) $(OBJECTS) -o main.exe

%.o: %.c
	$(CC) $(FFLAGS) -c $<

clean:
	rm -f $(OBJECTS) *.exe
```

Then run
```shell
> ./main.exe 1 1000
With 1 threads, clock_time = 1.11179e-01 (sec)
> ./main.exe 2 1000
With 2 threads, clock_time = 5.45759e-02 (sec)
> ./main.exe 3 1000
With 3 threads, clock_time = 3.86670e-02 (sec)
> ./main.exe 4 1000
With 4 threads, clock_time = 2.80859e-02 (sec)
> ./main.exe 5 1000
With 5 threads, clock_time = 2.92592e-02 (sec)
> ./main.exe 6 1000
With 6 threads, clock_time = 2.66871e-02 (sec)
> ./main.exe 7 1000
With 7 threads, clock_time = 2.54691e-02 (sec)
> ./main.exe 8 1000
With 8 threads, clock_time = 2.35331e-02 (sec)
```
## Using the ISU HPC-Class Cluster
>[!info] HPC-Class (http://www.hpc.iastate.edu)
HPC-Class is part of Nova Cluster now: https://www.hpc.iastate.edu/
guides/nova

SSH to HPC-Class cluster (will need VPN if off-campus)
```shell
ssh {netid}@nova.its.iastate.edu
```
- Use your ISU ID and password
- Type `bash` to get into bash shell
- Files can be transferred by scp:
```shell
scp <FILENAME> nova.its.iastate.edu:{path to your director}  
```
- Compile as usual
- Execution requires the use of `sbatch` command and a SBATCH script:
	- https://www.hpc.iastate.edu/guides/nova/slurm-script-generator-for-nova
- Help can be found here
	- https://www.hpc.iastate.edu/about/#community

Let's move to the HPC script generator
https://www.hpc.iastate.edu/guides/nova/slurm-script-generator-for-nova
Create an ASCII file (let's call it myjob) and use the script generator.
Then, in the ssh,
```shell
> make -f MakefileHPC
  gcc -Wall -std=c99 -fopenmp -c omp_hello.c
  gcc -lgomp omp_hello.o -o main.exe
  
> sbatch myjob

> squeue -u (your netid)

> more output.txt
Hello from thread 9 of 16
Hello from thread 14 of 16
Hello from thread 11 of 16
Hello from thread 8 of 16
Hello from thread 13 of 16
Hello from thread 15 of 16
Hello from thread 2 of 16
Hello from thread 7 of 16
Hello from thread 3 of 16
Hello from thread 12 of 16
Hello from thread 16 of 16
Hello from thread 4 of 16
Hello from thread 6 of 16
Hello from thread 1 of 16
Hello from thread 5 of 16
Hello from thread 10 of 16
```
## Lab Assignment
Reproduce example #3. Do it on your computer and then do it using the nova cluster. Submit screenshots.

For future reference, the Makefile inside NOVA looks like. Requires some different linking. The linking variables were in the notes, but i just didn't include them (mainly since I misunderstood them until I did this assignment.) Also needed to link `math.h` with `-lm`. 
```make
CC = gcc
FFLAGS = -Wall -std=c99 -fopenmp
LFLAGS = -lgomp
OBJECTS = example3.o matrix.o

main.exe: $( OBJECTS )
	$(CC) $( LFLAGS) $( OBJECTS ) -o main.exe -lm

%.o: %.c
	$(CC) $( FFLAGS) -c $<

clean:
	rm -f $( OBJECTS ) *.exe
```