---
tags:
  - Notes
  - STAT330
---
# Discrete Distributions: Geometric Distribution
## Geometric Distribution
Say we conduct an experiment where
- Each trial is Bernoulli with $\mathbb P(\text{success})=p$.
- Repeat the trials until you obtain the first success
Then $X=$ number of trials until first success. This random variable $X$ follows a __Geometric Distribution__
$$X\sim Geo(p)$$
where $p$ is the probability of success for each trial.

This gives us a _probability mass function_ of
1. $\mathrm{Im}(X)=\{ 1,2,3,4,\dots \}=\mathbb N$
2. $\mathbb P(X=x)=(1-p)^{x-1}p$
$$p_{X}(x)=(1-p)^{x-1}p \quad \text{for} \ x=1,2,3,\dots$$
The _cumulative distribution function_ is
$$F_{X}(t)=\mathbb P(X\leq t)=1-\mathbb P(X>t)=1-(1-p)^{\lfloor t \rfloor }$$
This then has the _expected value_:
$$\mathbb E(X)=\sum_{x=1}^{\infty}x(1-p)^{x-1}p=\dots=\frac{p}{(1-[1-p])^2}=\frac{1}{p}$$
And the _variance_:
$$\text{Var}(X)=\sum_{x=1}^{\infty}\left( x-\frac{1}{p} \right)^2(1-p)^{x-1}p=\dots=\frac{1-p}{p^2}$$

The Geometric Distribution also has the _"Memoryless"_ property:
$$\mathbb P(X\geq i+j\ \vert \ X\geq i)=\mathbb P(X\geq j) \ \text{for} \ i,j=0,1,2,\dots$$
## Geometric Distribution Examples
_Example_: Suppose we have an unfair 2-sided coin with $\mathbb P(\text{Head})=0.3$. We flip a coin until we get our first head, and stop flipping once we obtain the head.
What is the probability that
1. the first head occurs on the third flip?
2. we get the first head before the third flip?
3. we have to flip the coin at least 3 times, but at most 7 times to get the first head?
4. What is the expected number of flips until we obtain the first head?
5. What is the variance?

Define the RV: $X=\text{number of flips until head}$
Distribution: $X\sim Geo(0.3)$
This gives us $p_{X}(x)=(0.7)^{x-1}(0.3)$ and $F_{x}(t)=1-(0.7)^t$
1. What is the probability that the first head occurs on the third flip?
$$\mathbb P(X=3)=(0.7)^2(0.3)=0.147$$
2. What is the probability that we get the first head before the third flip?
$$
\begin{align}
\mathbb P(X<3)&=\mathbb P(X=1)+\mathbb P(X=2)=0.51 \\
\text{or}\\
&=\mathbb P(X\leq 2)=F_{X}(2)=1-(0.7)^2=0.51
\end{align}
$$
3. What is the probability that we have to flip the coin at least 3 times, but at most 7 times?
$$
\begin{align}
\mathbb P(3\leq X\leq 7)&= \mathbb P(2<X\leq 7)\\
&= F_{X}(7)-F_{X}(2) \\
&= (1-(0.7)^7) - (1-(0.7)^2) \\
&= 0.408
\end{align}
$$
4. What is the expected value?
$$\mathbb E(X)=\frac{1}{p}=\frac{1}{0.3}=3.33$$
5. What is the variance?
$$
\text{Var}(X)=\frac{1-p}{p^2}=\frac{1-0.3}{0.3^2}=7.78
$$