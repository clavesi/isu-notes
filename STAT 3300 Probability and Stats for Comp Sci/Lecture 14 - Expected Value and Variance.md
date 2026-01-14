---
tags:
  - Notes
  - STAT330
---
# Expected Value and Variance
## Expected Value
_Example_: Flip a coin 3 times. Let $X=$ number of heads obtained in 3 flips. The pmf of $X
 is 

| $x$        | 0   | 1   | 2   | 3   |
| ---------- | --- | --- | --- | --- |
| $p_{X}(x)$ | 1/8 | 3/8 | 3/8 | 1/8 |
 What number of heads do we "expect" to get
 - 0 obtained 1/8 of the time
 - 1 obtained 3/8 of the time
 - 2 obtained 3/8 of the time
 - 3 obtained 1/8 of the time
Intuitively, we can think about taking $0\left( \frac{1}{8} \right)+1\left( \frac{3}{8} \right)+2\left( \frac{3}{8} \right)+3\left( \frac{1}{8} \right)$ as the "expected" number of heads.
___
Let $X$ be a discrete random variable. The __expected value__ or __expectation__ of $h(X)$ is
$$
\mathbb E[h(X)]=\sum_{x}^{}h(x)p_{X}(x)=\sum_{x}^{}h(x)\mathbb P(X=x)
$$
A special version of this is when $h(x)=x$
$$
\mathbb E(X)=\sum_{x}^{}xp_{X}(x)=\sum_{x}^{}x\mathbb P(X=x)
$$
- $\mathbb E(X)$ is usually denoted by $\mu$
- $\mathbb E(X)$ is the weighted average of the $x$'s, where the weights are the probabilities of the $x$'s.
___
_Example_: Flip a coin 3 times. Let $X=$ number of heads obtained in 3 flips. The pmf of $X
 is 

| $x$        | 0   | 1   | 2   | 3   |
| ---------- | --- | --- | --- | --- |
| $p_{X}(x)$ | 1/8 | 3/8 | 3/8 | 1/8 |
Calculate the expected value of $X$
$$
\begin{align}
\mathbb E(X)&=\sum_{x}^{}xp_{X}(x)\\
&=0\mathbb P(X=0) + 1\mathbb P(X=1) + 2\mathbb P(X=2) + 3\mathbb P(X=3) \\
&= 0\left( \frac{1}{8} \right) + 1\left( \frac{3}{8} \right) + 2\left( \frac{3}{8} \right) + 3\left( \frac{1}{8} \right) \\
&= 1.5
\end{align}
$$
## Variance
The __variance__ of a random variable $X$ is
$$\text{Var}(X)=\mathbb E[(X-\mathbb E(X))^2]=\sum_{x}^{}(x-\mathbb E(X))^2\cdot p_{X}(x)$$
_SHORT CUT_ for variance:
$$
\begin{align}
\text{Var}(X)&=\mathbb E(X^2)-\mathbb [E(X)]^2 \\
&= \sum_{x}^{}x^2\mathbb P(X=x) - \left[ \sum_{x}^{}x\mathbb P(X=x) \right]^2
\end{align}
$$
It is precision in precision vs accuracy. It does not tell you that it's close to the expected, but how spread apart your points are.
![[precisionvsaccuracy.jpg]]

The __standard deviation__ of a random variable $X$ is
$$\sigma=\sqrt{ \text{Var}(X) }$$
- $\text{Var}(X)$ is usually denoted by $\sigma^2$
- Units for variance is squared units of $X$
- Units for standard deviation is same as units for $X$

_Example_: Flip a coin 3 times. Let $X=$ number of heads obtained in 3 flips. The pmf of $X
 is

| $x^2$      | 0   | 1   | 4   | 9   |
| ---------- | --- | --- | --- | --- |
| $x$        | 0   | 1   | 2   | 3   |
| $p_{X}(x)$ | 1/8 | 3/8 | 3/8 | 1/8 |
Calculate the variance and standard deviation of $X$
$\mathbb E(X)=\sum_{x}^{}xp_{X}(x)=1.5$
$\mathbb E(X^2)=\sum_{x}^{}x^2p_{X}(x)=0^2\left( \frac{1}{8} \right)+1^2\left( \frac{3}{8} \right)+2^2\left( \frac{3}{8} \right)+3^2\left( \frac{1}{8} \right)=3$

$\text{Var}(X)=\mathbb E(X^2)-[\mathbb E(X)]^2=3-1.5^2=0.75$
$\sigma=\sqrt{ \text{Var}(X) }=\sqrt{ 0.75 }=0.866$
$$1.5\pm 0.866$$
## Properties of $\mathbb E(X)$ & $\text{Var}(X)$
$X,Y$ are random variables and $a,b,c$ are constants
Operations with $\mathbb E(\cdot)$
1. $\mathbb E(aX)=a\mathbb E(X)$
2. $\mathbb E(aX+bY+c)=a\mathbb E(X)+b\mathbb E(Y)+c$
Operations with $\text{Var}(\cdot)$
1. $\text{Var}(aX)=a^2\text{Var}(X)$
2. $\text{Var}(aX+b)=a^2\text{Var}(X)$
3. $\text{Var}(aX+bY)=a^2\text{Var}(X)+b^2\text{Var}(Y)+2ab\text{Cov}(X,Y)$
	1. When $X,Y$ are independent, $\text{Cov}(X,Y)=0$. We'll talk more about independent define this covariance in another lecture.

__Chebyshev's Inequality__: For any positive real number $k$ random variable $X$ with variance $\sigma^2$:
$$\mathbb P(\lvert{X-\mathbb E(X)\rvert\le k\sigma)\ge 1-\frac{1}{k^2}}$$
Provides a bound on the probability that $X$ (random variable) lies within a certain number of standard deviations from $\mathbb E(X)$ (expected value).