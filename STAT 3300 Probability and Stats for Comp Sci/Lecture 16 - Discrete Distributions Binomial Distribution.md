---
tags:
  - Notes
  - STAT330
---
# Discrete Distributions: Binomial Distribution
## Binomial Distribution
Say we conduct multiple trials of identical and independent Bernoulli experiments where
- Each trial is independent of the other trials
- $\mathbb P(\text{Successs})=p$ for each trial
We are interested in the number of success after $n$ trials. The random variable $X$ is the number of successes in $n$ trials. This random variable $X$ follows a __Binomial Distribution__
$$X\sim Bin(n,p)$$
where $n$ is the number of trials and $p$ is the probability of success for each trial.
___
_Example_: Flip a coin 10 times and record the number of heads. Success = heads and $\mathbb P(\text{success})=p=0.5$. Then the distribution of $X$ is
$X\sim Bin(10, 0.5)$$
Then, the pmf of this is
1. $\mathrm{Im}(X)=\{ 0,1,2,3,4,\dots,n \}$
2. $\mathbb P(X=x)=?$
___
In general, the _probability mass function_ of a Binomial random variable can be written as
$$
p_{X}(x)=\begin{cases}
\binom{n}{x}p^x(1-p)^{n-x} & \text{for}\ x=0,1,2,\dots,n \\
0 & \text{otherwise}
\end{cases}
$$
The _cumulative distribution function_ is
$$F_{X}(t)=\mathbb P(X\leq t)=\sum_{x=0}^{\lfloor t \rfloor }\binom{n}{x}p^x(1-p)^{n-x}$$
where $\lfloor t \rfloor$ means floor. You add up the pmfs to obtain the cdf
This then has the _expected value_: $\mathbb E(X)=np$
And _variance_: $\text{Var}(X)=np(1-p)$
## IID Random Variables
__Independent and identically distributed (iid)__ random variables have properties that simplify calculations.
Suppose $Y_{1},\dots,Y_{n}$ are iid random variables
- Since they are identically distributed
$$
\begin{align}
&\mathbb E(Y_{1})=\mathbb E(Y_{2})=\dots=\mathbb E(Y_{n}) \\
&\rightarrow \mathbb E\left( \sum Y_{i} \right) = \sum \mathbb E(Y_{i})=n\mathbb E(Y_{1}) \\
 \\
&\text{Var}(Y_{1})=\text{Var}(Y_{2})=\dots=\text{Var}(Y_{n})
\end{align}
$$
- Since they are also independent
$$
\rightarrow \text{Var}\left( \sum Y_{i} \right)=\sum \text{Var}(Y_{i})=n\text{Var}(Y_{1})
$$
A Binomial random variable, $X$, is the sum of $n$ independent and identically distributed Bernoulli random variables, $Y_i$.
Let $Y_i$ be a sequence of iid Bernoulli RV, For $i=1,\dots,n$
$$
Y_{i}\overset{\text{iid}}{\sim} Bern(p)
$$
with $\mathbb E(Y_{i})=p$ and $\text{Var}(Y_{i})=p(1-p)$. Then,
$$X=\sum_{i=1}^{n}Y_{i}\sim Bin(n,p)$$
Then, we obtain $\mathbb E(X)$ and $\text{Var}(X)$ using properties of iid RVs.
$$
\begin{align}
\mathbb E(X)&=n\mathbb E(Y_{1})=np \\
\text{Var}(X)&=n\text{Var}(Y_{1})=np(1-p)
\end{align}
$$
## Examples
_Example_: A box contains 15 components that each have a defective rate of 5%. What is the probability that
1. exactly 2 out of 15 components are defective?
2. at most 2 components are defective?
3. more than 3 components are defective?
4. more than 1 but less than 4 components are defective?
5. the expected number of defectives?

How should we approach solving these types of problems? Always start by
1. Defining the random variable
2. Determine the RVs distribution and values for the parameters
3. Use appropriate pmf/cdf/$\mathbb E(X)$/$\text{Var}(X)$ formulas to solve

Define the RV: $X=$ number of defective components
State the distribution of $X$: $X\sim Bin(15, 0.05)$
$n=15,\ p=0.05$
1. What is the probability that exactly 2 out of 15 components are defective?
$$
\begin{align}
\mathbb P(X=2) &= \binom{15}{2}(0.05)^2(.95)^{15-2} \\
&= 0.135
\end{align}
$$
2. What is the probability that at most 2 components are defective?
$$
\begin{align}
\mathbb P(X\leq 2) &= \mathbb P(X=0)+\mathbb P(X=1)+\mathbb P(X=2) \\
&= F_{X}(2) \\
&= \binom{15}{0}(0.05)^0(0.95)^{15-0} + \binom{15}{1}(0.05)^1(0.95)^{15-1} + \binom{15}{2}(0.05)^2(0.95)^{15-2}\\
&= 0.964
\end{align}
$$
3. What is the probability that more than 3 components are defective?
$$
\begin{align}
\mathbb (X>3)&=\mathbb P(X=4)+\mathbb P(X=5)+\dots+\mathbb P(X=15) \\
&= 1-\mathbb P(X\leq 3) \\
&=1-F_{X}(3) \\
&= 1-0.995 \\
&=0.005
\end{align}
$$
4. What is the probability that more than 1 but less than 4 components are defective?
$$
\begin{align}
\mathbb P(1<X<4) &= \mathbb P(X=2)+\mathbb P(X=3) \\
&= 0.165 \\
\mathbb P(1<X\leq 3) &= F_{X}(3)-F_{X}(1) \\
&= 0.165
\end{align}
$$
5. What is the expected number of defectives?
$$\mathbb E(X)=np=15(0.05)=0.75$$
