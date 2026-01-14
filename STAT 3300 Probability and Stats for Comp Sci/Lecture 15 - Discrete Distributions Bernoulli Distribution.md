---
tags:
  - Notes
  - STAT330
---
# Discrete Distributions: Bernoulli Distribution
## Discrete Distributions
Common distributions for discrete random variables
- Bernoulli distribution ($X \sim Bern(p)$)
- Binomial distribution ($X\sim Bin(n,p)$)
- Geometric distribution ($X \sim Geo(p)$)
- Poisson distribution ($X \sim Pois(\lambda)$)
We will also discuss __joint distributions__ for 2 or more discrete random variables.
## Bernoulli Distribution
A __Bernoulli experiment__ is a random experiment with only 2 outcomes:
- Success (S)
- Failure (F)
where $\mathbb P(\text{Success})=\mathbb P(S)=p \ \text{for} \ p\in[0,1]$
---
_Example_:
1. Flip a coin: S=heads, F=tails
2. Watch stock prices: S=increase, F=decrease
3. Cancer screening: S=cancer, F=no cancer
---
Suppose we have a situation that matches a Bernoulli experiment. We obtain the outcome "success" with a probability $p$. When random variable X follows a Bernoulli Distribution, we write
$$X\sim Bern(p)$$
where $\sim$ means "is distributed as" the distribution name with parameters $p=\mathbb P(S)$).

We can then define a random variable $X$ as
$$
X=\begin{cases}
1&\text{Success (S)}\\ \\
0&\text{Failure (F)}
\end{cases}
$$

It also has its own _probability mass function_
1. $\mathrm{Im}(X)=\{ 0,1 \}$
2. $\mathbb P(X=1)=\mathbb P(S)=p$ and $\mathbb P(X=0)=\mathbb P(F)=1-p$
Which can be written as a table

| $x$        | 0     | 1   |
| ---------- | ----- | --- |
| $p_{X}(x)$ | $1-p$ | $p$ |
Or as a function:
$$
p_{X}(x)=\begin{cases}
p^x(1-p)^{1-x}&x\in\{0,1\}\\ \\
0 & \text{otherwise}
\end{cases}
$$
Typically, we use the above functional form to describe the pmf of Bernoulli random variables.

It can also be expressed in a _cumulative distribution function_
$$
F_{X}(t)=\mathbb P(X\leq t)=\begin{cases}
0 & t<0\\
1-p & 0\leq t<1\\
1 & t\geq 1
\end{cases}
$$

With the _expected value_: $\mathbb E(X)=p$
$$
\mathbb E(X)=\sum_{x\in \{ 0,1 \}}^{}x\mathbb P(X=x)=0(1-p)+1(p)=p
$$
And _variance_: $\text{Var}(X)=p(1-p)$
