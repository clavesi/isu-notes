---
tags:
  - Notes
  - STAT330
---
# Steady-State Markov Chain
## Steady-State
For a Markov chain $\{ X_{t}: t \in \mathcal{T} \}$, if a collection of limiting probabilities
$$\pi=\lim_{ h \to \infty } P_{h}(x),\ \ x \in \mathcal{X}$$
exists, then $\pi$ is called a __steady-state distribution__ of the Markov chain. (Note: $\pi$ is a distribution ($\pi=(\pi_{1}, \pi_{2},\pi_{3},\dots)$), not the value $3.14\dots$)
- This is the distribution of $X_{t}$ after many, many transitions!
1. Obtaining the steady-state distribution: $\pi=(\pi_{1},\pi_{2},\dots n \pi_{n})$ is the solution to the following set of linear equations
$$\pi P=\pi, \qquad \sum_{x\in \mathcal{X}} \pi_{x}=1$$
	($\sum_{x\in\mathcal{X}}\pi_{x}=1$ since each of the states should be in $\mathcal{X}$)
2. What is meant by the "steady state" of a Markov chain?
	- Suppose the system has reached its steady state, so that the distribution of the states is $P_{t}=\pi$
	- The state after one more transition is $P_{t+1}=P_{t}P=\pi P=\pi$
	- Thus, if a chain is in a steady state, the distribution stays the same after any subsequent transitions
3. The limit for $P^h$ (the h-step transition matrix is)
$$\Pi=\lim_{ h \to \infty }P^h=\begin{pmatrix}
\pi_{1} & \pi_{2} & \dots & \pi_{n} \\
\pi_{1} & \pi_{2} & \dots & \pi_{n} \\
\vdots & \vdots & \ddots & \vdots\\
\pi_{1} & \pi_{2} & \dots & \pi_{n} \\
\end{pmatrix} $$
	All the rows are equal and consist of the steady state probabilities $\pi_{x}$.
4. The steady-state distribution is not guaranteed to exist
	- Steady-state distribution may or may not exist
	- If a Markov chain is _regular_, then it has a steady state distribution (This is what we will check).
## Example
_Example_: Ames weather problem from the previous lecture. The state space was (sunny, rainy) = (1, 2), and we had the 1-step transition probability matrix.
- We can approximate the steady state distribution ($\pi$) by $P\cdot P \cdots P$ until convergence
$$P= \begin{pmatrix}
0.7 &0.3 \\
0.4 & 0.6
\end{pmatrix},\ P^{(2)}=\begin{pmatrix}
0.61 & 0.39 \\
0.52 & 0.48
\end{pmatrix},\ P^{(3)}=\begin{pmatrix}
0.583 & 0.417 \\
0.556 & 0.444
\end{pmatrix}$$
$$P^{(15)}\approx P^{(30)}\approx \begin{pmatrix}
0.5714 & 0.4286 \\
0.5714 & 0.4286
\end{pmatrix} = \begin{pmatrix}
\frac{4}{7} & \frac{3}{7} \\
\frac{4}{7} & \frac{3}{7}
\end{pmatrix} = \begin{pmatrix}
\pi_{1} & \pi_{2} \\
\pi_{1} & \pi_{2}
\end{pmatrix}$$
We have reached a point where all rows are the same. We just pick one of the rows to get our vector of steady probabilities.
$\pi=\left( \frac{4}{7}, \frac{3}{7} \right)$

| $X_{h}$ | 1   | 2   |
| ------- | --- | --- |
| $\pi$   | 4/7 | 3/7 |

Alternatively, we can obtain steady state distribution by solving the system of equations:
1. $\pi P=\pi$
2. $\sum_{x\in\mathcal{X}}\pi_{x}=1$
$$
\begin{align}
(\pi_{1}, \pi_{2})\begin{pmatrix}
0.7 & 0.3 \\
0.4 & 0.6
\end{pmatrix} &= (\pi_{1}, \pi_{2})\\
\\
0.7\pi_{1}+0.4\pi_{2} &= \pi_{1}\\
0.3\pi_{1}+0.6\pi_{2} &= \pi_{2}\\
 \\
0.7\pi_{1}+0.4\pi_{2} &= \pi_{1} \\
0.4\pi_{2}&=0.3\pi_{1} \\
\pi_{2} &= \frac{3}{4}\pi_{1} \\
 \\
\pi_{1}+\pi_{2} &=1 \\
\pi_{1}+\frac{3}{4}\pi_{1} &=1 \\ \\
\pi_{1} &=\frac{4}{7} \\
\pi_{2} &= \frac{3}{7} \\
\pi &= \left( \frac{4}{7}, \frac{3}{7} \right)
\end{align}
$$
_Main Idea_: No matter what initial distribution $P_{0}$ we start with, after a large number of steps, the probability distribution converges to approximately $(\frac{4}{7}, \frac{3}{7})$. This is called the steady state distribution ($\pi$).
## Regular Markov Chain
A Markov Chain $\{ X_{t} \}$ with transition matrix $P$ is said to be __regular__ if, for _some_ $n$, _all_ entries of $P^{}(n)$ are positive ($>0$).
Any regular Markov chain has a steady-state distribution.
1. Not every Markov chain has a steady-state distribution. Why? Consider the following transition matrix:$$P = \begin{pmatrix}
0 & 1 \\
1 & 0
\end{pmatrix}$$
	then
$$ P^{2k}=\begin{pmatrix}
1 & 0 \\
0 & 1
\end{pmatrix},\ P^{2k-1}=\begin{pmatrix}
0 & 1 \\
1 & 0
\end{pmatrix} \quad \forall k\in \mathbb N $$
2. As long as we find _some_ $n$ such that _all_ entries of $P^{(n)}$ are positive, then the chain is regular. This does not mean that a regular Markov chain has to posses this property for all $n$. Consider the following transition matrix: 
$$P=\begin{pmatrix}
 0 & 0 & 1 \\
\frac{2}{3} & 0 & \frac{1}{3} \\
\frac{1}{2} & \frac{1}{4} & \frac{1}{4}
\end{pmatrix}$$
	then
$$P^2=\begin{pmatrix}
0.500 & 0.250 & 0.250 \\
0.167 & 0.083 & 0.750 \\
0.292 & 0.063 & 0.646
\end{pmatrix}$$
This Markov chain is regular since $P^{(2)}$ contains all positive elements even though the one-step transition matrix $P$ contain non-positive elements.