---
tags:
  - Notes
  - MATH4240
---
# Iterative Methods for Solving Linear Systems
## Model Equation: Poisson Equation
### Heat/Diffusion Equation
Partial differential equation (PDE) for $u(t,x)$ in one space dimension $x$ and time $t$.
- $u$ represents temperature in a 1-dimensional metal rod or concentration of a chemical diffusing in a tube of water

The PDE is
$$u(t,x)_{,t}=Du(t,x)_{,x,x}+g(t,x)$$
where subscripts represent partial derivatives:
$$u_{,t} \coloneqq \frac{\partial u}{\partial t}\quad \text{and}\quad u_{,x,x} \coloneqq \frac{\partial^2 u}{\partial x^2}$$
$D$ = *diffusion coefficient* (assumed constant in space and time)
$g(t,x)$ = *source term* (heat or chemical being added/removed)

Also needs *initial conditions* $u(0,x)$ and *boundary conditions* $u(t,a),\ u(t,b)$.
### Steady State Distribution
If $g(t,x)=g(x)$ does not depend on time and if the boundary conditions do not depend on time, then $u(t,x)$ will converge to a **steady-state** distribution satisfying
$$0=Du(x)_{,x,x}+g(x)$$
(by setting $u_{,t}=0$).

This is now an ordinary differential equation (ODE) for $u(x)$. We can solve this on an interval, say $0\leq x \leq 1$, with boundary conditions:
$$u(0)=\alpha \quad \text{and}\quad u(1)=\beta$$
If we let $f(x)=\frac{g(x)}{D}$, then we arrive at the ODE:
$$
\begin{align}
-u''(x)&=f(x)\\
u(0)=\alpha \quad &\text{and}\quad u(1)=\beta
\end{align}
$$
*Example*: $\alpha=20,\beta=60,f(x)\equiv 0$ (no heat source)
$$
\begin{align}
u'' &= 0 \implies u(x)=a+bx \\
u(0)&=a=20 \\
u(1)&=20+b=60 \implies b = 40 \\
u(x)&=40x+20
\end{align}
$$
So no heat source implies a *linear variation* in the stead-state

*More interesting example*: $\alpha=20,\beta=60,f(x)\equiv 100e^x$
$$
\begin{align}
u(x)=&a + bx + ce^x \implies u''(x)=ce^x=-100e^x \implies c=-100 \\
u(0) =& a-100 = 20 \implies a=120 \\
u(1)=&120+b-100e = 60 \implies b = 100e-60 \\
&\therefore u(x) = 120 + (100e-60)x - 100e^x
\end{align}
$$
![[steadystateplote100.png]]
For more complicated equations, *numerical methods* must generally be used, giving approximations at discrete points.
![[steadystateplote100approx.png]]
#### Finite Difference Method
Define grid points $x_{i}=ih$ in interval $0\leq x\leq 1$ where
$$h=\frac{1}{N+1}$$
So $x_{0}=0$ and $x_{N+1}=1$ are the *boundary points* and $x_{1},x_{2},\dots,x_{n}$ are the $N$ equally spaced *interior points*.
Let $U_{i} \approx u(x_{i})$ denote the approximate solution. We know $U_{0}=\alpha$ and $U_{N+1}=\beta$ from boundary conditions,
*Idea*: replace differential equations for $u(x)$ by a system for $N$ algebraic equations for $U_{i}$ values $(i=1,2,\dots,N)$.
$$U_{i} \approx u(x_{i}),\qquad u_{,x}\left( x_{i+\frac{1}{2}} \right) \approx \frac{U_{i+1}-U_{i}}{h},\qquad u_{,x}\left( x_{i-\frac{1}{2}} \right) \approx \frac{U_{i}-U_{i-1}}{h}$$
So we can approximate the second derivate at $x_{i}$ by
$$
\begin{align}
u_{,x,x}(x_{i}) &\approx \frac{1}{h}\left[ u_{,x}\left( x_{i+\frac{1}{2}} \right) -u_{,x}\left( x_{i-\frac{1}{2}} \right)\right] \\
&\approx \frac{1}{h}\left[ \frac{U_{i+1}-U_{i}}{h} - \frac{U_{i}-U_{i-1}}{h} \right] \\
&= \frac{1}{h^2}(U_{i-1}-2U_{i}+U_{i+1})
\end{align}
$$
This gives coupled systems of $N$ linear equations:
$$-U_{i-1}+2U_{i}-U_{i+1}=h^2 f(x_{i})$$
for $i=1,2,\dots,N$. With $U_{0}=\alpha$ and $U_{N+1}=\beta$.
### Tridiagonal Linear System
$$
\begin{align}
-\alpha + 2U_{1} - U_{2} &= h^2 f(x_{1}) &\qquad (i&=1)\\
-U_{1} + 2U_{2} - U_{3} &= h^2 f(x_{2}) &\qquad (i&=2)\\
\vdots \\
-U_{N-2} + 2U_{N-1} - U_{N} &= h^2 f(x_{N-1}) &\qquad (i&=N-1)\\
-U_{N-1} + 2U_{N} - \beta &= h^2 f(x_{N}) &\qquad (i&=N)
\end{align}
$$
For $N=5$:
$$
\begin{bmatrix}
2 & -1 & 0 & 0 & 0\\
-1 & 2 & -1 & 0 & 0\\
0 & -1 & 2 & -1 & 0\\
0 & 0 & -1 & 2 & -1\\
0 & 0 & 0 & -1 & 2
\end{bmatrix}\begin{bmatrix}
U_{1} \\ U_{2} \\ U_{3} \\ U_{4} \\ U_{5}
\end{bmatrix}
=
\begin{bmatrix}
h^2f(x_{1})+\alpha\\
h^2f(x_{2})\\
h^2f(x_{3})\\
h^2f(x_{4})\\
h^2f(x_{5})+\beta
\end{bmatrix}
$$General $N \times N$ system requires $O(N^3)$ FLOPs to solve. But a tridiagonal $N\times N$ system requires $O(N)$ FLOPs.
### 2D Heat/Diffusion Equation
The 1D equation generalizes to
$$u_{,t}(t,x,y) = D(u_{,x,x}(t,x,y) + u_{,y,y}(t,x,y)) + g(t,x,y)$$
on some domain in the $xy$-plane with initial and boundary condition.
We will only consider a rectangle: $0\leq x\leq 1$ and $0\leq y \leq 1$.
We consider the steady-state equation $\left( f(x,y) = \frac{g(x,y)}{D} \right)$
$$
\begin{align}
-u_{,x,x}(x,y)-u_{,y,y}(x,y) &= f(x,y)\qquad &\text{in} \qquad &0<x<1,\ \ 0<y<1 \\
u(0,y) &= B_{\text{left}}(y) \qquad &\text{for} \qquad & 0\leq y\leq 1 \\
u(1,y) &= B_{\text{right}}(y) \qquad &\text{for} \qquad & 0\leq y\leq 1 \\
u(x,0) &= B_{\text{bottom}}(y) \qquad &\text{for} \qquad & 0\leq x\leq 1 \\
u(x,1) &= B_{\text{top}}(y) \qquad &\text{for} \qquad & 0\leq x\leq 1
\end{align}
$$
This is a PDE in two spatial variables (**Poisson equation**).
*Note*: if $f\equiv 0$, then it's called a **Laplace equation**
#### Finite Difference Method
$$U_{ij} \approx u(x_{i},y_{j}),\qquad u_{,x,x} \approx \frac{U_{i+1\ j}-2U_{ij}+U_{i-1\ j}}{h^2},\qquad u_{,y,y} \approx \frac{U_{i\ j+1}-2U_{ij}+U_{i\ j-1}}{h^2}$$
Discrete equations:
$$
\begin{align}
4U_{ij} - U_{i-1\ j} - U_{i+1\ j} - U_{i\ j+1} - U_{i\ j-1} &= h^2f(x_{i},y_{j})\qquad&\text{for}\quad\begin{cases}
i=1,2,\dots,N \\
j=1,2,\dots,N
\end{cases} \\
U_{0j}=B_{\text{left}}(y_{j}),\quad U_{N+1 \ j} &= B_{\text{right}}(y_{j})\qquad&\text{for}\quad j=1,2,\dots,N \\
U_{i0}=B_{\text{bottom}}(x_{i}),\quad U_{i\ N+1} &= B_{\text{top}}(x_{i})\qquad&\text{for}\quad i=1,2,\dots,N
\end{align}
$$
ON an $N\times N$ grid, where $h = \frac{1}{N+1}$, this gives a linear system of $N^2$ equations in $N^2$ unknowns.
Matrix is $N^2 \times N^2$:
	e.g. on 100 by 100 grid, matrix is $10,000 \times 10,000$
		Contains $(10,000)^2=100,000,000$ entries
	Matrix is *sparse*: each row has at most 5 nonzeros out of $N^2$ entries! ($\approx 50,000$ non-zeros) But structure is no longer tridiagonal.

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
![[finitedifferencemethod.png]]
## Simple Iteration Methods

## Lab Assignment
None, just look over code from lecture for next time. Also don't forgot about the proposal due Sunday night.