---
tags:
  - Notes
  - STAT330
---
# Poisson Process
Consider a continuous-time, discrete-state stochastic process $\{ X_{t} \}$, where at each time $t\in [0,\infty], X_{t}$ represents say, the number of hits on a webpage. This is a typical example of stochastic process and it has a special name: a __Poisson Process__.
Recall:
1. Poisson pmf: $P(X=x)=\frac{e^{-\lambda}\lambda^x}{x!}$ where $X$ is the number of occurrences of some event
2. Exponential pdf: $f_{X}(x)=\lambda e^{-\lambda x}$ for $x \geq 0$, and $\lambda$ is the rate (# occurrences per unit time). $\mathbb E(X)=\frac{1}{\lambda}, \text{Var}(X)=\frac{1}{\lambda^2}$. $X$ is the waiting time for an event to happen (once).
3. Exponential cdf: $P(X\leq t)=1-e^{-\lambda t}$ for all $t \geq_{0}$
4. Gamma distribution: Let $X \sim \text{Gamma}(\alpha, \lambda)$. $X$ is the time until the $\alpha^\text{th}$ occurrence of some event.

A stochastic process $\{ X_{t} \}$ is called _homogeneous_ Poisson process with rate $\lambda$, if:
1. For $t\geq 0, X_{t} \ \text{takes values in}\ \{ 0,1,2,3,\dots \}$
2. The distribution depends only on length of interval. For any $0\leq t_{1} < t_{2}$:
$$X_{t_{2}}- X_{t_{1}} \sim \text{Pois}(\lambda(t_{2}-t_{1}))$$
3. Non-overlapping intervals are independent. For any $0 \leq t_{1} < t_{2} \leq t_{3} < t_{4}$
$$X_{t_{2}}-X_{t_{1}}\ \text{is independent from}\ X_{t_{4}}-X_{t_{3}}$$
Jargon: $\{ X_{t} \}$ is a "counting process" with independent Poisson increments.

_Example_: A counter of the number of hits on our webpage in the Exponential distribution lecture is an example of a Poisson process with rate $\lambda = 5\text{/min}$. 
- Here _arrival_ times are generated from Exp(5). $X_{t}$ counts numbers of hits until (and including) time $t$ mins.
- For example, if the third hit comes at time $t=1$ minutes, and the fourth at time $t=1.5$ minutes, then $X_{t}=3$ for $t\in[1, 1.5)$

In general...
1. $X_{t}$ can be thought of as the number of occurrences until time $t$ ($t$ is in units of the time frame)
2. Similarly, $X_{t_{2}}-X_{t_{1}}$ is the number of occurrences in the interval $(t_{1}, t_{2}]$
3. We assume that $X_{0}=0$
4. For each $t$, $X_{t}\sim \text{Pois}(\lambda t)$, since:
$$X_{t}=X_{t}-X_{0} \sim \text{Pois}(\lambda(t-0))=\text{Pois}(\lambda t)$$

For a given Poisson process $\{ X_{t} \}$ we define occurrences as
$$O_{0}=0, O_{j}=\text{time of the }j^\text{th}\text{ occurence}=\text{the first }t\text{ for which}\ X_{t}\geq j$$
and the inter-arrival times between successive hits:
$$I_{j}=O_{j}-O_{j-1}\ \text{for}\ j=1,2$$
The time until the $k^\text{th}$ hit $O_{k}$ is therefore given as the sum of inter-arrival times $O_{k}=I_{1}+\dots+I_{k}$
## Equivalence Theorem
_Theorem_:
$\{ X_{t} \}$ is a Poisson process with rate $\lambda \Longleftrightarrow \text{the inter-arrival times}\ I_{1},I_{2},\dots\ \text{are iid Exp}(\lambda)$.
_Corollary_:
If $\{ X_{t} \}$ is a Poisson process with rate $\lambda$, the time until the $k^\text{th}$ hit $O_{k}$ is a $\text{Gamma}(k,\lambda)$ distributed random variable.

_Example_: Hits on a popular web page occur according to a Poisson process with a rate of 10 hits/min. Observation begins at noon.
1. Evaluate the probability of 2 or less hits in the first minute
	$X_{1} \sim \text{Pois}(10\cdot 1) = \text{Pois}(10)$
$$\mathbb P(X_{!} \leq 2)=F_{X_{1}}(2)=e^{-10}+10\cdot e^{-10}+\left( \frac{10^2}{2} \right)e^{-10}=0.0028$$
2. Evaluate the probability that the time to the first hit exceeds 10 seconds
	$O_{1}\sim \text{Exp}(\lambda=10)$ (in minutes)
$$\mathbb P\left( O_{1}> \frac{1}{6} \right)=1-\mathbb P\left( O_{1} \leq \frac{1}{6} \right)=1-(1-e^{-10\cdot 1/6})=e^{-5/3}=0.1889$$
3. Evaluate the mean and the variance of the time to the 4th hit
	$O_{4}\sim \text{Gamma}(k=4, \lambda=10)$, so
$$
\begin{align}
\mathbb E(O_{4})&=\frac{k}{\lambda}=\frac{4}{10}=0.4\ \text{minutes} \\
\text{Var}(O_{4})&= \frac{k}{\lambda^2}=\frac{4}{100}=0.04\ \text{minutes}^2
\end{align}
$$
4. Evaluate the probability that the time to the 4th hit exceeds 24 seconds.
	We need $\mathbb P\left( O_{4} > \frac{24}{60} \right)$. We'll use the Gamma-Poisson formula:
$$
\begin{align}
\mathbb P(O_{4} > 0.4) &= \mathbb P(X<4)\ \text{where}\ X\sim \text{Pois}(10\cdot 0.4) \\
&= \mathbb P(X \leq 3) \\
&= F_{X}(3) \\
&= 0.433
\end{align}
$$