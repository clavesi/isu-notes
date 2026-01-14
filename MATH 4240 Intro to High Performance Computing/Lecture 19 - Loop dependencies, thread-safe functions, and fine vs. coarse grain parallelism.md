---
tags:
  - Notes
  - MATH4240
---
# Loop dependencies, thread-safe functions, and fine vs. coarse grain parallelism
*Recall*:  `omp parallel` vs `omp parallel for`

```c
#pragma omp parallel num_threads(thread_count)
for (int i=1; i<=10; i++) {
	printf(" i = %i\n", i);
}
```
This code will be executed on *each thread*. Therefore, with 2 threads, 20 lines will be printed.

```c
#pragma omp parallel for num_threads(thread_count)
for (int i=1; i<=10; i++) {
	printf(" i = %i\n", i);
}
```
This code only prints 10 lines, independent of how many threads are used.
## Loop dependencies
```c
for (int i=0; i<N; i++) {
	z[i] = x[i] + y[i];
	w[i] = cos(z[i]);
}
```
Here, there's *data dependence* between the two statements in this loop. The value `w[i]` cannot be computed before `z[i]`.
However, this can be parallelized with a `parallel for` since the same thread will always execute  both statements in the right order for each `i`.
```c
#pragma omp parallel for num_threads(thread_count)
for (int i=0; i<N; i++) {
	z[i] = x[i] + y[i];
	w[i] = cos(z[i]);
}
```

For our matrices,
```c
matrix matrix_mult_v3 (const matrix* A, const matrix* B)
{
	const int rowsA = A->rows; const int colsA = A->cols;
	const int rowsB = B->rows; const int colsB = B->cols;
	assert (colsA == rowsB); matrix C = new_matrix (rowsA ,colsB);
	
	matrix Btranspose = new_matrix_v2 (colsB ,rowsB);
	
#pragma omp parallel for
	for (int i=1; i<= rowsA; i++)
		for (int j=1; j<= colsB; j++)
		{ mget(Btranspose ,i,j) = mgetp(B,j,i); }
	
#pragma omp parallel for
	for (int i=1; i<= rowsA; i++)
		for (int j=1; j<= colsB; j++)
			for (int k=1; k<= colsA; k++)
			{ mget(C,i,j) += mgetp(A,i,k)*mget(Btranspose ,j,k); }
	
	delete_matrix (& Btranspose );
	return C;
}
```
This works since `mget(C,i,j)` is only modified by thread handling row `i`.

We can test this difference:
```c
int main() {
	// Get dimensions
	int N=0;
	printf("\n     Input N: ");
	scanf("%i", &N);
	assert(N>0);
	
	// Create some matrices
	matrix A = new_matrix(N,N)
	matrix B = new_matrix(N,N)
	
	int num_threads = 0;
#pragma omp parallel
	num_threads = omp_get_num_threads();
	
#pragma omp parallel for
	for (int i=1; i<=N; i++)
	{
		for (int j=1; i<=N; i++)
		{
			mget(A,i,j) = (double)(i + j)/((double)(2*N));
			mget(B,i,j) = (double)(i - j)/((double)(N));
		}
	}
	
	const double time1 = omp_get_wtime();
	matrix C1 = matrix_mult_v2(&A, &B);
	const double time2 = omp_get_wtime();
	matrix C2 = matrix_mult_v3(&A, &B);
	const double time3 = omp_get_wtime();
	
	double err = 0.0;
#pragma omp parallel for reduction (+:err)
	for (int i=1; i<=N; i++)
	{
		for (int j=1; i<=N; i++)
		{
			double tmp = fabs(mget(C1,i,j) - mget(C2,i,j));
//#pragma omp critical
			err += tmp;
		}
	}
	
	printf("\n");
}
```


We can have *loop-carried data dependence* like this
```c
for (int i=1; i<=N; i++)
{ 
	vget(x,i) = 1.0;
}

vget(x,1) = 5.0;

// Move that 5.0 value to the end by sequentially swapping forward
for (int i=2; i<=N; i++)
{
	vget(x,i) = vget(x, i-1);
}
```
Where the assignment for `i=3` must not be done before `i=2` or it may get the wrong value. Hence, this code cannot be parallelized.

---
*Example*: Solve ODE initial value problem
$$y'(t)=2y(t),\quad y(0)=1$$
with Euler's method
$$y(t+\Delta t) \approx y(t)+\Delta t\ y'(t) = (1+2\Delta t)y(t)$$
to approximate $y(t)=e^{2t}$ for $0 \leq t \leq 5$:
```c
const int N = 5000; // number of time steps
const double Tfinal = 5.0; // final time
const double dt = Tfinal/((double)N); // time-step

vget(y,1) = 1.0; // initial condition

// time-stepping loop
for (int n=2; n<= N; n++) {
	vget(y,n) = (1.0 + 2.0 * dt) * vget(y, n-1);
}
```
This cannot easily parallelize.

---
```c
vector x = new_vector(10);
double y = 0.0;

for (int i=1; i<=10; i++) {
	if (i==3) {
		y = 1.0;
	}
	vget(x,i) = y;
}
```
Again, there is *loop-carried data dependence* in this loop.
- In serial execution: only first two elements of `x` are 0.0
- With `#pragma parallel for` later indices (e.g. `i=6`) ***might*** be executed before `i=3`
## Thread-safe functions
Consider this code
```c
vector y = new_vector(N);

#pragma omp parallel for num_threads(thread_count)
for (int i=1; i<=N; i++) {
	vget(y,i) = myfcn(vget(x,i));
}
```
Does this give the same results as the serial version?

*Maybe not...* it depends on what the function does!

If this gives the same results regardless of the order threads call for different values of `i`, then the function is **thread-safe**.

For example,
```c
double function myfcn(const double x) {
	double z = exp(x);
	return z*cos(x);
}
```
Executing this function for one value of `x` is completely independent of execution for other values of `x`.

But, the same cannot be said for this one
```c
double function myfcn(const double x) {
	double z;
	scanf("%lf", &z);
	return z*cos(x);
}
```
This will work in serial, but if threads execute in different order, you'll get different results.
## Fine vs Coarse grain parallelism
**Fine grain** means you can parallelize at the level of individual loops, splitting work for each loop between threads.

**Coarse grain** means you can split the problem up into large pieces and have each thread deal with one piece.

You may need to synchronize or share information at some points. This is more similar to what must be done in MPI.

**Domain decomposition** means splitting up a problem on a large domain (e.g. 3D grid) into pieces that are handled separately (with suitable coupling).

---
***Example***: Normalizing a vector
Compute the normalized vector
$$\frac{x}{\lVert x \rVert_{1}}\quad \text{with}\quad \lVert x\rVert_{1} = \sum_{i=1}^{N}|x_{i}|$$
*Fine-grain*: using parallel for loops
```c
double norm = 0.0;

#pragma omp parallel for reduction(+:norm)
for (int i=1; i<=N; i++) {
	norm += fabs(vget(x,i));
}

#pragma omp parallel for
for (int i=1; i<=N; i++) {
	vget(x,i) = vget(x,i) / norm;
}
```
Note: must finish computing norm before changing any `x(i)`, so we are using an *implicit barrier* after the first loop. A barrier is a place in the code where we only continue once all the threads have reached this point.


Another *fine-grain* approach, forking threads only once
```c
for (int i=1; i<=N; i++) {
	vget(x,i) = -1.0;
}

double norm = 0.0;

const double time1 = omp_get_wtime();

#pragma omp parallel num_threads(thread_count)
{
#pragma omp for reduction(+:norm)
	for (int i=1; i<=N; i++) {
		norm == fabs(vget(x,i));
	}
	
#pragma omp barrier // not needed (implicit)

#pragma omp for
	for (int i=1; i<=N; i++) {
		vget(x,i) = vget(x,i) / norm;
	}
}
```


And a *coarse-grain* version. We assign blocks of `i` values to each thread. Threads must:\
- Compute thread's contribution to $\lVert x\rVert_{1}$
$$\text{norm\_thread} = \sum_{\text{istart}}^{\text{iend}} |x_{i}|$$
- Collaborate to compute the total value of $\lVert x\rVert_{1}$
$$\lVert x\rVert_{1} = \sum_{\text{thread}} \text{norm\_thread}$$
- Loop over `i = istart,iend` to divide $x_{i}$ by $\lVert x\rVert_{i}$
```c
#pragma omp parallel num_threads(thread_count)
{
	const int my_rank = omp_get_thread_num();
	
	const int N_per_thread = N/thread_count;
	const int istart = (my_rank * N_per_thread) + 1;
	const int iend = (my_rank + 1) * N_per_thread;
	
	double norm_thread = 0.0;
	for (int i=istart; i<=iend; i++) {
		norm_thread += fabs(vget(x,i));
	}
	
#pragma omp critical
	norm += norm_thread;
	
#pragma omp barrier // needed here
	for (int i=istart; i<=iend; i++) {
		vget(x,i) = vget(x,i) / norm;
	}
}
```

---
***Example***: Shared exit criterion
System of ODEs (each equation is decoupled from others):
$$u_{m}'(t)=c_{m}u_{m}(t)\quad \text{for}\quad t>0,\quad \mathbf{ICs}:u_{m}(0)=\eta_{m}$$
for $m=,1,2,\dots,M$.
*Exact solution*: $u_{m}(t)=e^{c_{m}t}\eta_{m}$
*Euler method*: $u_{m}(t+\Delta t) \approx u_{m}(t) + \Delta t\ c_{m}u_{m}(t) = (1+c_{m}\Delta t)u_{m}(t)$
Now we have a new issue, we need to stop time-stepping when any of the $u_{i}(t)$ value exceeds 100 (which will certainly happen as long as $c_{j}>0$ for some $j$).

*Idea*: Each time step, compute `umax =` maximum value of $u_{m}$ over all $m$ and exit time-stepping if `umax > 100`.
Each thread has a private variable `umax_thread` for the maximum value of $u_{m}$ for its values of $m$.
Each thread updates shared `umax` based on its `umax_thread`. This needs to be done in *crticial sections*. Also need two *barriers* to make sure all threads are in sync at certain points.

```c
int main(int argc, char* argv[]) {
	void usage(const char* prog_name);
	srand(time(NULL));
	
	if (argc != 3) { usage(argv[0]); }
	const int thread_count = strtol(argv[1], NULL, 10);
	const int N = strol(argv[2], NULL, 10);
	if (thread_count < 1 || N < 1) { usage(argv[0]) } 
	
	const double Tfinal = 100.0; // final time
	const double dt = Tfinal / ((double)N) // time-step
	const int M = 12800;
	vector u = new_vector(M);
	vector c = new_vector(M);
	vector t = new_vector(M);
	
#pragma omp parallel for num_threads(thread_count)
	for (int m=1; m<=M; m++) {
		vget(u,m) = 1.0;
	}
	
#pragma omp parallel for num_threads(thread_count)
	for (int m=1; m<=M; m++) {
		for (int k=1; k<=100; k++) {
			vget(c,m) += ((double)(rand() % 10000)) / 1000000.0;
		}
	}
	
	double c_max = 0.0;
	int m_c_max = 0;
	for (int m=1; m<=M; m++) {
		if (vget(c,m) > c_max) {
			c_max = vget(c,m);
			m_c_max = m;
		}
	}
	
#pragma omp parallel for num_threads(thread_count)
	for (int m=1; m<=M; m++) {
		vget(t,m) = 0.0;
	}
	
	int m_store;
	double umax;
	const double time1 = omp_get_wtime();
	
#pragma omp parallel num_threads(thread_count)
	{
		const int my_rank = omp_get_thread_num();
		const int M_per_thread = M/thread_count;
		const int mstart = (my_rank * M_per_thread) + 1;
		const int mend = (my_rank + 1) * M_per_thread;
	
		for (int n=1; n<=N; n++) {
			double umax_thread = 0.0;
			int m_max = 0;
#pragma omp single
			umax = 0.0;
			for (int m=mstart; m<=mend; m++) {
				vget(u,m) = (1.0+vget(c,m)*dt)*vget(u,m);
				vget(t,m) = vget(t,m)+dt;
				if (vget(u,m) > umax_thread) {
					umax_thread = vget(u,m);
					m_max = m;
				}
			}
#pragma omp critical
			if (umax_thread > umax) {
				umax = umax_thread;
				m_store = m_max;
			}
#pragma omp barrier
			if (umax > 100.0) { break;}
#pragma omp barrier
		}
	}
}
```
## Lab Assignment
Compute the 2 norm (fine and coarse grain)
$$\lVert x\rVert_{2}=\left(\sum_{i=1}^{N}|x_{i}|^2\right)^{1/2}=M$$
has two steps
$$
\begin{align}
M &= \sum_{i=1}^{N}|x_{i}|^2 \\
M &= M^{1/2}
\end{align}
$$
Compute
$$\frac{x}{\lVert x \rVert_{2}}$$
so
$$\left\lVert  \frac{x}{\lVert x\rVert_{2}}  \right\rVert_{2}=1$$
For the $M=M^{1/2}$, place it below `#omp single`