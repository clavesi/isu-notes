---
tags:
  - Notes
  - STAT330
---
# Exponential Distribution
The __exponential distribution__ is commonly used to model waiting times between single occurrences, and lifetimes of electrical/mechanical devices. It is similar to the [[Lecture 18 - Discrete Distributions Poisson Distribution|poisson distribution]]. 

We define the RV $X$ to be the time between occurrences (rare events). This means $X$ follows the exponential distribution
$$X\sim Exp(\lambda)$$
where $\lambda>0$ is the rate parameter.

This has the _probability density function_:
- $\mathrm{Im}(X)=(0,\infty)$
- $f_{X}(x)=\begin{cases}\lambda e^{-\lambda x} & \text{for}\ x\geq 0\\0&\text{otherwise} \end{cases}$
It has the _cumulative distribution function_
$$
F_{X}(t)=\begin{cases}
1-e^{-\lambda x} & \text{for}\ t\geq 0 \\
0 & \text{for}\ t < 0
\end{cases}
$$
The _expected value_
$$\mathbb E(X)=\frac{1}{\lambda}$$
And the _variance_
$$\text{Var}(X)=\frac{1}{\lambda^2}$$
## Examples
_Example_: Suppose you create a website and are interested in modeling the time between hits to your website. On average, you receive 5 hits per minute.
Define the RV: $X=\text{time between hits to your website}$
Distribution of $X$: $X\sim Exp(\lambda)=Exp(5)$
1. What is the expected time between hits?
$$\mathbb E(X)=\frac{1}{\lambda}=\frac{1}{5}$$
2. What is the variance of time between hits?
$$\text{Var}(X)=\frac{1}{\lambda^2}=\frac{1}{25}$$
3. What is the probability that we wait at most 40 seconds ($\frac{2}{3}$ mins) before someone visits your website?
$$
\begin{align}
\mathbb P\left( X \leq \frac{2}{3} \right) &= F_{X}\left( \frac{2}{3} \right) \\
&= 1-e^{-5(\frac{2}{3})} \\
&= 1-e^{- 10/3} \\
&= 0.964
\end{align}
$$
4. How long do we have to wait to observe a first hit with probability 0.9?
$$
\begin{align}
\mathbb P(X\leq x)&=0.9 \\
F_{X}(x) &= 0.9 \\
1-e^{-5x} &= 0.9 \\
e^{-5x} &= 0.1 \\
-5x &= \ln(0.1) \\
x &= -\frac{\ln(0.1)}{5} \\
x &= 0.461 \ \text{mins}
\end{align}
$$
## Memoryless Property
In the example above, we said that we start observing at time 0. Does that choice affect our analysis?
Say there is no hit in the first minute, what is the probability that we get a hit in the next 40 seconds?
$$
\begin{align}
\mathbb P(\text{obtain hit by 1 min 40 sec}\ \vert \ \text{no hit in first min})&= \mathbb P\left( X\leq \frac{5}{3} \biggr| X  >1\right) \\
&=\frac{\mathbb P\left( X\leq \frac{5}{3} \cap X>1 \right)}{\mathbb P(X>1)} \\
&= \frac{\mathbb P\left( 1\leq X\leq \frac{5}{3} \right)}{\mathbb P(X>1)} \\
&= \frac{F_{X}\left( \frac{5}{3} \right)-F_{X}(1)}{1-F_{X}(1)} \\
&= 0.964
\end{align}
$$
This is exactly the same as $\mathbb P\left( X\leq \frac{2}{3} \right)$ which we calculated in part 3 of the example above.
This shows that
$$\mathbb P\left(Y\leq t+s\ |\ Y\geq s\right)=1-e^{-\lambda t}=\mathbb P(Y\leq t)$$
Essentially, we only care about how much time has passed since we started measuring. We don't care about the past. This is the __memoryless property__, which the [[Lecture 17 - Discrete Distributions Geometric Distribution|geometric distribution]] also had.