---
tags:
  - Notes
  - STAT330
---
# Gamma Distribution
The __gamma distribution__ is commonly used to model the total time for a procedure composed of $\alpha$ independent occurrences, where the time between each occurrence follows $Exp(\lambda)$.
If a random variable follows a gamma distribution,
$$X\sim \textit{Gamma}(\alpha,\lambda)$$
where $\lambda>0$ is the rate parameter and $\alpha>0$ is the shape parameter.

This has the _probability density function_
- $\mathrm{Im}(X)=(0,\infty)$
$$f(x)=\begin{cases}
\frac{\lambda^\alpha}{\Gamma(\alpha)} x^{\alpha-1}e^{-\lambda x}&\text{for}\ x>0 \\ 0 & \text{otherwise}
\end{cases}$$
where $\Gamma(\alpha)=\int_{0}^\infty x^{\alpha-1}e^{-x}dx$ is called the __gamma function__

It has the _cumulative distribution function_
$$F_{X}(t)=\int_{0}^t f(x)dx=\frac{\lambda^\alpha}{\Gamma(\alpha)}\int_{0}^t x^{\alpha-1}e^{-\lambda x}dx$$
The _expected value_
$$\mathbb E(X)=\frac{\alpha}{\lambda}$$
And the _variance_
$$\text{Var}(X)=\frac{\alpha}{\lambda^2}$$
## Examples
_Example_: Compilation of a computer program consists of 3 blocks that are processed sequentially, one after the other. Each block is independent of the other blocks, and takes Exponential time with mean of 5 minutes. We are interested in the total compilation time.
Define the RV: $T=\text{total compilation time}$
Distribution of $T$: $T\sim Gamma(\alpha,\lambda)=Gamma( ?, ?)$
What should we use for $\alpha$ and $\lambda$?
- $\alpha=3$ because there are 3 independent occurrences (blocks) in the full procedure
- $\lambda=\frac{1}{5}$ because it's the expected time for each occurrence that has mean of 5 minutes ($\mathbb E(T)=\frac{1}{\lambda}=\frac{1}{5}$)
$$T\sim Gamma\left( 3, \frac{1}{5} \right)$$
1. What is the expected value of total compilation time?
$$\mathbb E(T)=\frac{\alpha}{\lambda}=\frac{3}{\frac{1}{5}}=15\ \text{min}$$
2. What is the variance of total compilation time?
$$\text{Var}(T)=\frac{\alpha}{\lambda^2}=\frac{3}{(\frac{1}{5})^2}=75\ \text{min}^2$$
3. What is the probability for the entire program to be compiled in less than 12 minutes?
$$\mathbb P(T<12)=?$$
## Gamma-Poisson Formula
We could answer the above question using the Gamma CDF directly, but this would require repeated integration by parts.
Instead, we can turn this Gamma problem into a Poisson problem using the __Gamma-Poisson formula__.
For $T\sim Gamma(\alpha, \lambda)$ and $X\sim Pois(\lambda t)$
$$
\begin{align}
\mathbb P(T>t)&=\mathbb P(X<\alpha) \\
\text{and} \\
\mathbb P(T\leq t)&=\mathbb P(X\geq \alpha)
\end{align}
$$

So, back to our problem
3. What is the probability for the entire program to be compiled in less than 12 minutes?
	1. Define our Gamma random variable
$$T\sim Gamma(\alpha,\lambda)=Gamma\left(3, \frac{1}{5} \right)$$
	2. Convert the Gamma RV ($T$) into a Poisson RV ($X$)
$$X\sim Pois(\lambda t)=Pois\left( \frac{1}{5}\cdot 12 \right)=Pois(2.4)$$
	3. Use Gamma-Poisson formula
$$
\begin{align}
\mathbb P(T<12)&=\mathbb P(T\leq 12) \\
&= \mathbb P(X\geq 3) \\
&=1-F_{X}(2) \\
&= 1-0.5697 \\
&= 0.4303
\end{align}
$$
4. What is the probability that it takes at least 5 minutes to compile the entire program?
$$
\begin{align}
\mathbb P(T\geq 5) &= \mathbb P(T>5) \\
X\sim Pois\left( \frac{1}{5} \cdot 5 \right) \\
\mathbb P(T>5)&=\mathbb P(X<3) \\
&= \mathbb P(X\leq 2) \\
&= F_{X}(2) \\
&=0.92
\end{align}
$$