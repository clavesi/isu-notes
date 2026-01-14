---
tags:
  - Notes
  - MATH4240
---
# Some MPI Examples
## Rest of the semester
- Thursday, November 20th: No lecture, professor will be in lab from 11am-1pm to discuss final projects.

Final Presentations dates
- Tuesday, December 2nd: First day of final presentations. I will randomly select some students to present on this day. Each student will get ≈ 15 minutes to present and Q & A.
- Thursday, December 4th: Second day of final presentations. I will randomly select some students to present on this day. Each student will get ≈ 15 minutes to present and Q & A.
- Tuesday, December 9th: Third day of final presentations. I will randomly select some students to present on this day. Each student will get ≈ 15 minutes to present and Q & A.
- Thursday, December 11th: Fourth day of final presentations. I will randomly select some students to present on this day. Each student will get ≈ 15 minutes to present and Q & A.
***NOTE***: All registered students are required to attend the final presentation days.

Then turn in for the report
- Tuesday, December 16th: Final reports are due by 11:59pm. Submit a PDF version of your report via Canvas.
# Tuesday, December 16th: Final reports are due by 11:59pm. 
Submit a PDF version of your report via Canvas.
## MPI Implementation of Jacobi & Gauss-Seidel
### Jacobi
Recall [[Lecture 22 - Iterative Methods for Solving Linear Systems#Finite Difference Method|Finite Difference Method]] and [[Lecture 22 - Iterative Methods for Solving Linear Systems#Tridiagonal Linear System|Tridiagonal Linear System]] mentioned last class and that the $i^{th}$ equation in the linear system
$$-U_{i-1}+2U_{i}-U_{i+1}=h^2f(x_{i})$$
has the Jacobi iteration:
$$-U_{i-1}^{(k)} + 2U_{i}^{(k+1)} - U_{i+1}^{(k)}=h^2 f(x_{i}) \quad\implies\quad U_{i}^{(k+1)}=\frac{1}{2}\left[U_{i-1}^{(k)}+U_{i+1}^{(k)}+h^2f(x_{i})\right]$$
So that a single iteration with boundary conditions:
$$
\begin{align}
&U_{1}^{(k+1)}=\frac{1}{2}\left[\alpha + U_{2}^{(k)} + h^2f(x_{1})\right] \\
&\mathbf{for}\quad i=2: (N-1) \\
&\qquad U_{i}^{(k+1)}=\frac{1}{2}\left[U_{i-1}^{(k)} + U_{i+1}^{(k)} + h^2f(x_{i})\right]  \\
&\mathbf{end} \\
&U_{N}^{(k+1)}=\frac{1}{2}\left[U_{N-1}^{(k)} + \beta + h^2f(x_{N})\right]
\end{align}
$$
```c
#include <stdlib.h>
#include <stdio.h>
#include <math.h>
#include <string.h>
#include <assert.h>
#include <mpi.h>
#include "vector.h"

void usage(const char* prog_name);

int main(int argc, char const* argv[])
{
    // Functions needed
    void WriteSoln(const int my_rank, const vector * x, const vector * U, const int NumIters, const char* filename);
    void Iterate(const double alpha, const double beta, const vector * rhs, const vector * Uold, vector * U, double* error);
    double func(const double x);
    double Max(double a, double b);
    void send_boundary_data(const int my_rank, const int comm_sz, const double U1, const double UN);
    void receive_boundary_data(int my_rank, int comm_sz, double alpha, double beta, double* alpha_local, double* beta_local);

    // Setup MPI code
    int my_rank, comm_sz;
    MPI_Init(NULL, NULL);
    MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);
    MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);

    FILE* file = fopen("num_processors.data", "w");
    fprintf(file, "%i\n", comm_sz);
    fclose(file);

    // Grab the global N parameter and set the local N parameter
    int N;
    void get_input(int argc, char* argv[], const int my_rank, const int comm_sz, int* N);
    get_input(argc, argv, my_rank, comm_sz, &N);
    const int N_local = N / comm_sz;
    // must have at least 1 interior node per processor
    assert(N_local >= 1);
    const double h = 1.0 / ((double)(N + 1));
    const double h2 = pow(h, 2);

    // Dimension vectors
    vector U = new_vector(N_local);
    vector Uold = new_vector(N_local);
    vector x = new_vector(N_local);
    vector rhs = new_vector(N_local);
    int NumIters = 0;
    const int MaxIters = 200000;
    const double tol = 1.0e-8;
    // Boundary conditions
    const double alpha = 20.0;
    const double beta = 60.0;

    // Initial guess
    for (int i = 1; i <= N_local; i++)
    {
        const double xtmp = ((double)(i + my_rank * N_local)) * h;
        vget(x, i) = xtmp;
        vget(Uold, i) = alpha + xtmp * (beta - alpha);
        vget(rhs, i) = func(xtmp) * h2;
    }

    // Print initial guess to file
    char proc_number[10];
    sprintf(proc_number, "%i", my_rank);
    char filename[80];
    strcpy(filename, "Jacobi0_proc");
    strcat(filename, proc_number);
    strcat(filename, ".data");
    WriteSoln(my_rank, &x, &Uold, NumIters, filename);

    double time_start;
    if (my_rank == 0) {
        time_start = MPI_Wtime();
    }

    // ------------------------------
    // Main iteration
    // ------------------------------
    int mstop = 0;
    double error_local,
        error,
        alpha_local,
        beta_local;
    while (mstop == 0) {
        // Starting a new iteration
        NumIters++;

        // Send and receive boundary data
        const double U1 = vget(Uold, 1);
        const double UN = vget(Uold, N_local);
        send_boundary_data(my_rank, comm_sz, U1, UN);
        receive_boundary_data(my_rank, comm_sz, alpha, beta, &alpha_local, &beta_local);

        // Local Jacobi iteration
        Iterate(alpha_local, beta_local, &rhs, &Uold, &U, &error_local);

        // Calculate local errors and propagate to process 0
        if (my_rank != 0) {
            MPI_Send(&error_local, 1, MPI_DOUBLE, 0, 0, MPI_COMM_WORLD);
        }
        else {
            error = error_local;
            for (int i = 1; i < comm_sz; i++) {
                MPI_Recv(&error_local, 1, MPI_DOUBLE, i, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
                error = Max(error, error_local);
            }
        }

        // Send error as calculated by process 0 to all other processes
        if (my_rank == 0) {
            for (int i = 1; i < comm_sz; i++) {
                MPI_Send(&error, 1, MPI_DOUBLE, i, 0, MPI_COMM_WORLD);
            }
        }
        else {
            MPI_Recv(&error, 1, MPI_DOUBLE, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
        }

        // Check if we're done
        //   if yes then exit, otherwise continue
        if ((error < tol) || (NumIters >= MaxIters)) {
            mstop = 1;
        }
        else {
            copy_vector(&U, &Uold);
        }
    }

    // Print elapsed time
    if (my_rank == 0)
    {
        double time_end = MPI_Wtime();
        double time_elapsed = time_end - time_start;
        printf(" NP = %2i, N = %i, NumIters = %i, ""error = %11.5e, Elapsed time = %20.13e\n", comm_sz, N, NumIters, error, time_elapsed);
    }

    // Print final guess to a file
    strcpy(filename, "Jacobi1_proc"); strcat(filename,
        proc_number);
    strcat(filename, ".data");
    WriteSoln(my_rank, &x, &U, NumIters, filename);

    // Free up memory
    delete_vector(&U); delete_vector(&Uold);
    delete_vector(&x); delete_vector(&rhs);

    // End program
    MPI_Finalize();
    return 0;
}

void get_input(int argc, char* argv[], const int my_rank, const int comm_sz, int* N)
{
    if (my_rank == 0) {
        if (argc != 2) {
            usage(argv[0]);
        }

        *N = strtol(argv[1], NULL, 10);
        if (*N <= 0) {
            usage(argv[0]);
        }
        if (*N % comm_sz != 0) {
            usage(argv[0]);
        }

        for (int i = 1; i < comm_sz; i++)
        {
            MPI_Send(N, 1, MPI_INT, i, 0, MPI_COMM_WORLD);
        }
    }
    else {
        MPI_Recv(N, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
    }
}

void WriteSoln(const int my_rank, const vector* x, const vector* U, const int NumIters, const char* filename)
{
    const int N = U->size;
    FILE* file = fopen(filename, "w");

    fprintf(file, "%i\n", NumIters);
    for (int i = 1; i <= N; i++) {
        const double xtmp = vgetp(x, i);
        const double Utmp = vgetp(U, i);
        fprintf(file, "%24.15e %24.15e\n", xtmp, Utmp);
    }
    fclose(file);
}

void send_boundary_data(const int my_rank, const int comm_sz, const double U1, const double UN)
{
    const int last_rank = comm_sz - 1;
    if (comm_sz == 1) {
        return;
    }
    else {
        if (my_rank == 0) {
            MPI_Send(&UN, 1, MPI_DOUBLE, 1, 0, MPI_COMM_WORLD);
        }
        else if (my_rank == last_rank) {
            MPI_Send(&U1, 1, MPI_DOUBLE, last_rank - 1, 0, MPI_COMM_WORLD);
        }
        else {
            MPI_Send(&U1, 1, MPI_DOUBLE, my_rank - 1, 0, MPI_COMM_WORLD);
            MPI_Send(&UN, 1, MPI_DOUBLE, my_rank + 1, 0, MPI_COMM_WORLD);
        }
    }
}

void receive_boundary_data(int my_rank, int comm_sz, double alpha, double beta, double* alpha_local, double* beta_local)
{
    const int last_rank = comm_sz - 1;
    if (comm_sz == 1) {
        *alpha_local = alpha;
        *beta_local = beta;
    }
    else {
        if (my_rank == 0) {
            MPI_Recv(beta_local, 1, MPI_DOUBLE, 1, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
            *alpha_local = alpha;
        }
        else if (my_rank == last_rank) {
            MPI_Recv(alpha_local, 1, MPI_DOUBLE, last_rank - 1, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
            *beta_local = beta;
        }
        else {
            MPI_Recv(alpha_local, 1, MPI_DOUBLE, my_rank - 1, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
            MPI_Recv(beta_local, 1, MPI_DOUBLE, my_rank + 1, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
        }
    }
}

void Iterate(const double alpha, const double beta, const vector* rhs, const vector* Uold, vector* U, double* error)
{
    double Max(double a, double b);
    const int N = U->size;
    const int Nm1 = N - 1;
    *error = 0.0;

    vgetp(U, 1) = 0.5 * (alpha + vgetp(Uold, 2) + vgetp(rhs, 1));
    *error = Max(*error, fabs(vgetp(U, 1) - vgetp(Uold, 1)));

    for (int i = 2; i <= Nm1; i++) {
        vgetp(U, i) = 0.5 * (vgetp(Uold, i - 1) + vgetp(Uold, i + 1) + vgetp(rhs, i));
        *error = Max(*error, fabs(vgetp(U, i) - vgetp(Uold, i)));
    }
    vgetp(U, N) = 0.5 * (beta + vgetp(Uold, N - 1) + vgetp(rhs, N));
    *error = Max(*error, fabs(vgetp(U, N) - vgetp(Uold, N)));
}

double Max(double a, double b)
{
    return (a > b) ? a : b;
}

double func(const double x)
{
    return 100.0 * exp(x);
}

void usage(const char* prog_name)
{
    if (prog_name == NULL) {
        prog_name = "program";
    }
    fprintf(stderr, "Usage: %s <N>\n", prog_name);
    fprintf(stderr, "  N is the number of interior grid points (must be positive integer and divisible by number of processes)\n");
    exit(EXIT_FAILURE);
}

```

Plotting the output
![[jacobi1d0iter.png]]
![[jacobi1dlotsiter.png]]

On the HPC, the speedup is
```
NP = 1, N = 160000, NumIters = 200000, error = 5.25547e-09,
Elapsed time = 1.2338917994499e+02

NP = 2, N = 160000, NumIters = 200000, error = 5.25547e-09,
Elapsed time = 6.2355560064316e+01

NP = 4, N = 160000, NumIters = 200000, error = 5.25547e-09,
Elapsed time = 3.2486866950989e+01

NP = 8, N = 160000, NumIters = 200000, error = 5.25547e-09,
Elapsed time = 1.9523512840271e+01

NP = 16, N = 160000, NumIters = 200000, error = 5.25547e-09,
Elapsed time = 1.0742941141129e+01
```
### Gauss-Seidel
What about Gauss-Seidel?
A single iteration with boundary conditions
$$
\begin{align}
&U_{1}^{(k+1)}=\frac{1}{2}\left[\alpha + U_{2}^{(k)} + h^2f(x_{1})\right] \\
&\mathbf{for}\quad i=2: (N-1) \\
&\qquad U_{i}^{(k+1)}=\frac{1}{2}\left[U_{i-1}^{(k+1)} + U_{i+1}^{(k)} + h^2f(x_{i})\right]  \\
&\mathbf{end} \\
&U_{N}^{(k+1)}=\frac{1}{2}\left[U_{N-1}^{(k+1)} + \beta + h^2f(x_{N})\right]
\end{align}
$$
The problem is that this formulation has a loop-carried dependency. Must update $U_{i-1}$ before we can update $U_{i}$. Is there a way out of this?

*Idea*: Treat first grid point on each processor as a Jacobi update. All subsequent updates can be done using Gauss-Seidel.
- Good news, this is a very minor modification of parallel Jacobi
- Bad news, we lose some in iteration count since this is not true Gauss-Seidel
A single iteration with boundary conditions
$$
\begin{align}
&U_{\text{istart}}^{(k+1)}=\frac{1}{2}\left[U_{\text{istart}}^{(k)} + U_{\text{istart}+1}^{(k)} + h^2f(x_{\text{istart}})\right] \\
&\mathbf{for}\quad i=(\text{istart}+1): \text{iend} \\
&\qquad U_{i}^{(k+1)}=\frac{1}{2}\left[U_{i-1}^{(k+1)} + U_{i+1}^{(k)} + h^2f(x_{i})\right]  \\
&\mathbf{end} \\
&U_{\text{iend}}^{(k+1)}=\frac{1}{2}\left[U_{\text{iend}-1}^{(k+1)} + U_{\text{iend}+1}^{(k)} + h^2f(x_{\text{iend}})\right]
\end{align}
$$
so our output becomes
![[gaussseidelplot0iter.png]]
![[gaussseidelplotlotsiter.png]]
So we got a similar approximation after only three-fifths the number of iterations than before.
#### Red-Black
*Another idea*: Re-order the points to remove the loop-carried dependency. Use the so-called red-black ordering.
- Good news, this is 100% equivalent to true Gauss-Seidel
- Bad news, slight change in MPI program
**Red-black ordering**: Iterate through points with odd index first $i=1,3,5,\dots$ and then even index points $i=2,4,6,\dots$. Then all black points can be updated in any order, all red points can then be updated in any order. Same asymptotic convergence rate as natural ordering.

```c
// ... using code from before...
	// ===== in main() =====
	
	// starting a new iteration
	Numiters = NumIters + 1;
	
	// send and receive boundary data
	double U1 = vget(Uold, 1);
	double UN = vget(Uold, N_local);
	send_boundary_data (my_rank, comm_sz, U1, Un);
	receive_boundary_data(my_rank, comm_sz, alpha, beta, &alpha_local, &beta_local);
	
	// local Red iterations
	error_local = 0.0;
	RedItearte(alpha_local, beta_local, &rhs, &Uold, &U, &error_local);
	
	// send and receive boundary
	double U1 = vget(Uold, 1);
	double UN = vget(Uold, N_local);
	send_boundary_data (my_rank, comm_sz, U1, Un);
	receive_boundary_data(my_rank, comm_sz, alpha, beta, &alpha_local, &beta_local);
	
	// local Black iteration
	error_local = 0.0;
	BlackIterate(alpha_local, beta_local, &rhs, &Uold, &U, &error_local);
// ...

void RedIterate(const double alpha, const double beta, const vector* rhs, const vector* Uold, vector* U, double* error) {
	double Max(double a, double b);
	const int N = U->size;
	const int Nm1 = N-1;
	// N is even
	assert(N%2 == 0);
	
	// Red point update (aka odd points)
	vgetp(U,1) = 0.5 * ( vgetp(Uold, 2) + alpha + vgetp(rhs, 1) );
	*error = Max(*error, fabs( vgetp(U, 1) - vgetp(Uold, 1) ));
	for (int i=3; i<=Nm1; i=i+2) {
		vgetp(U,i) = 0.5 * ( vgetp(Uold, i+1) + vgetp(Uold, i-1) + vgetp(rhs, i) );
		*error = Max(*error, fabs( vgetp(U, i) - vgetp(Uold, i) ));
	}
}

void BlackIterate(const double alpha, const double beta, const vector* rhs, const vector* Uold, vector* U, double* error) {
	double Max(double a, double b);
	const int N = U->size;
	const int Nm2 = N-2;
	// N is even
	assert(N%2 == 0);
	
	// Black point update (aka even points)
	for (int i=2; i<=Nm2; i=i+2) {
		vgetp(U,i) = 0.5 * ( vgetp(Uold, i+1) + vgetp(Uold, i-1) + vgetp(rhs, i) );
		*error = Max(*error, fabs( vgetp(U, i) - vgetp(Uold, i) ));
	}
	vgetp(U,N) = 0.5 * ( vgetp(Uold, N-1) + alpha + vgetp(rhs, N) );
	*error = Max(*error, fabs( vgetp(U, N) - vgetp(Uold, N) ));
}
```
then has the outcome
![[redblack1d0iter.png]]
![[redblack1dlotsiter.png]]
## Higher Dimensions?
![[l23highdim.png]]
Matrix has **block tridiagonal** structure:
$$
A = \frac{1}{h^2}\begin{bmatrix}
T  & -1 &    &   \\
-1 &  T & -1 &   \\
   & -1 &  T & -1\\
   &    & -1 &  T
\end{bmatrix},\quad
T=\begin{bmatrix}
4  & -1 &    &   \\
-1 &  4 & -1 &   \\
   & -1 &  4 & -1\\
   &    & -1 &  4
\end{bmatrix},\quad
I=\begin{bmatrix}
1 &  &    &   \\
&  1 &  &   \\
   &  &  1 & \\
   &    &  &  1
\end{bmatrix}
$$

Parallelization in 2D:
![[l23highdim2d.png]]
The partition on the right requires less communication.
With $m^2$ processors on grid with $N^2$ points:
$2N(m^2-1)$ boundary points on left     vs     $4N(m-1)$ boundary points on right
## MPI Implementation of Passive Transport
```c
#include <stdlib.h>
#include <stdio.h>
#include <math.h>
#include <mpi.h>
#include <assert.h>
#include <string.h>
#include "vector.h"

int main(int argc, char* argv[])
{
    // Functions needed
    void WriteSoln(const int my_rank,
        const vector * x, const vector * U,
        const double time, const char* filename);
    double func(const double x);
    void send_boundary_data(const int my_rank, const int comm_sz,
        const double U1, const double UN);
    void receive_boundary_data(const int my_rank, const int comm_sz,
        const double alpha, const double beta,
        double* alpha_local, double* beta_local);

    // Setup MPI code
    int comm_sz, my_rank;
    MPI_Init(NULL, NULL);
    MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);
    MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);

    FILE* file = fopen(" num_processors .data", "w");
    fprintf(file, "%i\n", comm_sz);
    fclose(file);

    // Grab the global N parameter
 // and set the local N parameter
    int N;
    void get_input(int argc, char* argv[],
        const int my_rank, const int comm_sz, int* N);
    get_input(argc, argv, my_rank, comm_sz, &N);
    const int N_local = N / comm_sz;
    // must have at least 1 interior node per processor
    assert(N_local >= 1);
    const double h = 1.0 / ((double)N);
    // Dimension vectors
    vector Unew = new_vector(N_local);
    vector U = new_vector(N_local);
    vector x = new_vector(N_local);
    double time = 0.0;

    // Initial condition
    for (int i = 1; i <= N_local; i++)
    {
        double xtmp = ((double)(i + my_rank * N_local) - 0.5) * h;
        vget(x, i) = xtmp;
        vget(U, i) = func(xtmp);
    }

    // Print initial guess to a file
    char proc_number[10];
    char frame_number[10];
    char filename[80];
    sprintf(proc_number, "%i", my_rank);
    sprintf(frame_number, "%i", 0);
    strcpy(filename, "q");
    strcat(filename, frame_number);
    strcat(filename, "_");
    strcat(filename, proc_number);
    strcat(filename, ".data");
    WriteSoln(my_rank, &x, &U, time, filename);

    // Get time
    double time_start;
    if (my_rank == 0)
    {
        time_start = MPI_Wtime();
    }

    // -----------------------------------
    // Main time stepping loop
    // -----------------------------------
    double dt = 0.95 * h;
    const double Tfinal = 1.0;
    const int NumFrames = 10;
    const double T_per_frame = Tfinal / ((double)NumFrames);
    const int NumSteps_per_frame = (int)(T_per_frame / dt + 0.5);
    dt = T_per_frame / ((double)NumSteps_per_frame); // reset dt
    double nu = dt / h; // CFL number
    const int NumSteps = NumSteps_per_frame * NumFrames;

    for (int nframe = 1; nframe <= NumFrames; nframe++)
    {
        for (int n = 1; n <= NumSteps_per_frame; n++)
        {
            // send and receive boundary data
            send_boundary_data(my_rank, comm_sz,
                vget(U, 1), vget(U, N_local));
            double UleftBC, UrightBC;
            receive_boundary_data(my_rank, comm_sz,
                vget(U, N_local), vget(U, 1),
                &UleftBC, &UrightBC);
            // time - stepping method
            time += dt;
            vget(Unew, 1) = vget(U, 1) - 0.5 * nu * (vget(U, 2) - UleftBC)
                + 0.5 * pow(nu, 2) * (vget(U, 2) - 2.0 * vget(U, 1) +
                    UleftBC);
            for (int i = 2; i < N_local; i++)
            {
                vget(Unew, i) = vget(U, i) - 0.5 * nu * (vget(U, i + 1) -
                    vget(U, i - 1))
                    + 0.5 * pow(nu, 2) * (vget(U, i + 1) - 2.0 * vget(U, i) + vget
                    (U, i - 1));
            }
            vget(Unew, N_local) = vget(U, N_local) - 0.5 * nu * (
                UrightBC - vget(U, N_local - 1))
                + 0.5 * pow(nu, 2) * (UrightBC - 2.0 * vget(U, N_local) +
                    vget(U, N_local - 1));

            // reset for next step
            copy_vector(&Unew, &U);
        }
    }
}

void send_boundary_data(const int my_rank, const int comm_sz,
    const double U1, const double UN)
{
    const int last_rank = comm_sz - 1;
    if (comm_sz == 1)
    {
        return;
    }
    else
    {
        if (my_rank == 0)
        {
            MPI_Send(&UN, 1, MPI_DOUBLE, 1, 0,
                MPI_COMM_WORLD);
            MPI_Send(&U1, 1, MPI_DOUBLE, last_rank, 0,
                MPI_COMM_WORLD);
        }
        else if (my_rank == last_rank)
        {
            MPI_Send(&UN, 1, MPI_DOUBLE, 0, 0,
                MPI_COMM_WORLD);
            MPI_Send(&U1, 1, MPI_DOUBLE, last_rank - 1, 0,
                MPI_COMM_WORLD); 50
        }
        else
        {
            MPI_Send(&U1, 1, MPI_DOUBLE, my_rank - 1, 0,
                MPI_COMM_WORLD);
            MPI_Send(&UN, 1, MPI_DOUBLE, my_rank + 1, 0,
                MPI_COMM_WORLD);
        }
    }
}

void receive_boundary_data(const int my_rank, const int comm_sz,
    const double Uleft, const double Uright,
    double* Uleft_local, double* Uright_local)
{
    const int last_rank = comm_sz - 1;
    if (comm_sz == 1)
    {
        *Uleft_local = Uleft;
        *Uright_local = Uright;
    }
    else
    {
        // THEN RECEIVE
        if (my_rank == 0)
        {
            MPI_Recv(Uleft_local, 1, MPI_DOUBLE, last_rank, 0,
                MPI_COMM_WORLD, MPI_STATUS_IGNORE);
            MPI_Recv(Uright_local, 1, MPI_DOUBLE, 1, 0,
                MPI_COMM_WORLD, MPI_STATUS_IGNORE);
        }
        else if (my_rank == last_rank)
        {
            MPI_Recv(Uleft_local, 1, MPI_DOUBLE, last_rank - 1, 0,
                MPI_COMM_WORLD, MPI_STATUS_IGNORE);
            MPI_Recv(Uright_local, 1, MPI_DOUBLE, 0, 0,
                MPI_COMM_WORLD, MPI_STATUS_IGNORE);
        }
        else
        {
            MPI_Recv(Uleft_local, 1, MPI_DOUBLE, my_rank - 1, 0,
                MPI_COMM_WORLD, MPI_STATUS_IGNORE);
            MPI_Recv(Uright_local, 1, MPI_DOUBLE, my_rank + 1, 0,
                MPI_COMM_WORLD, MPI_STATUS_IGNORE);
        }
    }
}
```

Then for
```shell
mpirun -np 16 main.exe 320
```
has the outcome
![[1dpassivetransport0.png]]
![[1dpassivetransport1.png]]
![[1dpassivetransport2.png]]
![[1dpassivetransport3.png]]
![[1dpassivetransport4.png]]
![[1dpassivetransport5.png]]
![[1dpassivetransport6.png]]
![[1dpassivetransport7.png]]
![[1dpassivetransport8.png]]
![[1dpassivetransport9.png]]
![[1dpassivetransport10.png]]
## Lab Assignment
None. We're just focusing on final project
