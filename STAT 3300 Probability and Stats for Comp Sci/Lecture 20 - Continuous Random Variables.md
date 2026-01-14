---
tags:
  - Notes
  - STAT330
---
# Continuous Random Variables
A __discrete random variable__ is in the sample space ($\Omega$) that maps to a finite or countably infinite set in $\mathbb R$.
- $\{ 1,2,3 \}, \{ 1,2,3,4,\dots \}$
A __continuous random variable__ is in the sample space ($\Omega$) that maps to an uncountable set in $\mathbb R$.
- $(0, \infty), (10,20)$
 
We have learned about discrete RVs in the previous module. All properties of discrete RVs have direct counterparts for continuous RVs. For example, summations ($\sum$) used for RVs are replaced by integrals ($\int$) for continuous RVs.

Let $X$ be a continuous random variable. The _cumulative distribution function (cdf)_ of $X$ is
$$F_{X}(t)=\mathbb P(X\leq t)$$
All cdf properties discussed before hold
- $0\leq F_{X}(t)\leq 1$
- $F_{X}$ is non-decreasing
- $\lim_{ t \to -\infty }F_{X}(t)=0$ and $\lim_{ t \to \infty }F_{X}(t)=1$
- $F_X$ is right-continuous with respect to $t$
The cdf for continuous RV is also continuous (i.e. it's not a step function like for discrete)

For a continuous variable $X$ with cdf $F_{X}$, the __probability density function (pdf)__ of $X$ is defined as
$$f_{X}(x)=F_{X}'(x)=\frac{d}{dx}F_{X}(x)$$
Note: this is NOT the probability mass function (pmf)
Properties of pdf:
- $f_{X}(x)\geq 0$  for all $x$
- $\int_{-\infty}^{\infty}f_{X}(x)dx=1$
Additionally, for a continuous random variable $X$,
- $F_{X}(t)=\mathbb P(X\leq t)=\int_{-\infty}^{t}f_{X}(x)dx$ for any $t\in\mathbb R$
	- $f_{X}(x)\neq\mathbb P(X=x)$
- $\mathbb P(a\leq X\leq b)=\int_{a}^{b}f_{X}(x)dx$ for any $a,b\in\mathbb R$
- $\mathbb P(X=a)=\mathbb P(a\leq X\leq a)=\int_{a}^{a}f_{X}(x)dx=0$ for any $a\in \mathbb R$
	- $\mathbb P(x\leq a)=\mathbb P(x<a)$

## Examples
_Example 1_: Let $Y$ be the time (in yrs) until the first major failure of a new disk drive. Suppose the probability density function (pdf) of $Y$ is given by
$$f_{Y}(y)=\begin{cases}
0&y\leq 0 \\
e^{-y} & y> 0
\end{cases}$$
1. Check whether $f_Y(y)$ is a valid density function
	We need to check the 2 properties of pdfs
	1. $f_{Y}(y)$ is non-negative function on $\mathbb R$
	![[validpdfexample.png|250]]
	Yes
	2. $\int_{-\infty}^{\infty}f_{Y}(y)dy=1$
	$$\int_{-\infty}^{\infty}f_{Y}(y)dy=\int_{0}^{\infty}e^{-y}dy=-e^{-y}|_{0}^{\infty}=0-(-e^{-\infty})=\boxed{1}$$
2. What is the probability that the 1st major disk drive failure occurs _within_ the first year
$$\mathbb P(Y\leq 1)=\int_{0}^{1}e^{-y}dy=-e^{-1}-(-e^{-0})=1-e^{-1}=0.632$$
3. What is the probability that the 1st major disk drive failure occurs _before_ the first year?
	Remember, $\int_{a}^{a}g(x)dx=0$, so $\mathbb P(x<a)=\mathbb P(x\leq a)$
$$\mathbb P(Y<1)=\mathbb P(Y\leq 1)=0.632$$
4. What is the probability that the 1st major disk drive failure occurs _after_ the first year?
$$\mathbb P(Y>1)=\int_{1}^{\infty}e^{-y}dy=1-\mathbb P(Y\leq 1)=0.368$$
5. What is the probability that the 1st major disk drive failure occurs after the first year but before second year?
$$\int_{1}^{2}e^{-y}dy=-e^{-y}\biggr\rvert_{1}^{2}=-e^{-2}+e^{-1}=0.233$$
6. What is the cumulative distribution function (cdf) of $Y$?
$$
\begin{align}
F_{Y}(t)&=\mathbb P(Y\leq t) \\
&=\int_{0}^{t}e^{-y}dy \\
&=-e^{-y}\biggr\rvert_{0}^{t} \\
&=1-e^{-t}
\end{align}
$$
![[cdfpdfexample.png]]
___
__SHORT CUT__: Use the cdf to calculate desire probabilities instead of integrating the pdf for each problem
- Only need to integrate the pdf once to obtain the cdf
- Write any probability in terms of the cdf and plug in to solve

Back to _Example 1_:
- $\mathbb P(Y\leq 1)=F_{Y}(1)=1-e^{-1}=0.632$$
- $\mathbb P(Y> 1)=1-\mathbb P(Y\leq 1)=1-F_{Y}(1)=0.368$
- $\mathbb P(1<Y< 2)=F_{Y}(2)-F_{Y}(1)=(1-e^{-2})-(1-e^{-1})=0.233$
___
_Example 2_: Let $X$ be a random variable with the following probability density function (pdf)
$$f_{X}(x)=\begin{cases}
0 & \text{for} \ x < 0 \\
\frac{1}{2} & \text{for} \ 0\leq x \leq \frac{1}{2} \\
2x & \text{for} \ \frac{1}{2}< x < 1 \\
0 & \text{for} \ x \geq 1
\end{cases}$$
1. Give the cumulative distribution function (cdf) of $X$
$$
\begin{align}
t<0 &\Rightarrow F_{X}(t)=0 \\
t = 1 &\Rightarrow F_{X}(t)=1 \\
t \in \left[ 0, \frac{1}{2} \right] &\Rightarrow F_{X}(t)=\int_{0}^{t} \frac{1}{2}dx=\frac{1}{2}x\biggr\rvert_{0}^{t}\\
&=\frac{t}{2} \\
t\in\left( \frac{1}{2},1 \right) &\Rightarrow F_{X}(t)=\mathbb P(X\leq t)=\int_{0}^{1/2} \frac{1}{2}dx+\int_{\frac{1}{2}}^{t}2xdx=\frac{x}{2}\biggr\rvert_{0}^{1/2}+x^2\biggr\rvert_{\frac{1}{2}}^{t}& \\
&=\frac{1}{4}+\left(t^2-\frac{1}{4} \right) \\
&=t^2 \\
\text{thus} \\
F_{X}(t)=\begin{cases}
0 & t<0 \\
\frac{t}{2} & 0\leq t \leq \frac{1}{2} \\
t^2 & \frac{1}{2} < t < 1 \\
1 & t\geq 1
\end{cases}
\end{align}
$$
2. What is the probability that $X$ is less than 0.75?
$$
\begin{align}
\mathbb P(X<.75)&=\mathbb P(X\leq 0.75) \\
&= F_{X}(0.75) \\
&= (0.75)^2 \\
&= 0.5625
\end{align}
$$
3. What is the probability that X is between 0.3 and 0.7
$$
\begin{align}
\mathbb P(0.3<X<0.7)&=F_{X}(0.7)-F_{X}(0.3) \\
&= 0.7^2-\frac{0.3}{2} \\
&=0.34
\end{align}
$$
## Summary
__Discrete RV__
- $\mathrm{Im}(X)$ finite or countable infinite
- CDF: $F_{X}(t)=\mathbb P(X\leq t)=\sum_{x\leq t}p_{X}(x)$
- PMF: $p_{X}(x)=\mathbb P(X=x)$
- $E(h(X))=\sum_{x}h(x)p_{X}(x)$
- $E(X)=\sum_{x}xp_{X}(x)$
- $\text{Var}(X)=\mathbb E(X^2)-[\mathbb E(X)]^2$

__Continuous RV__
- $\mathrm{Im}(X)$ uncountable
- CDF: $F_{X}(t)=\mathbb P(X\leq t)=\int_{-\infty}^{t}f_{X}(x)dx$
- PDF: $f_{X}(x)=\frac{d}{dx}F_{X}(x)$
- $\mathbb E(h(X))=\int_{x}h(x)f_{X}(x)dx$
- $\mathbb E(X)=\int_{-\infty}^{\infty}xf_{X}(x)dx$
- $\text{Var}(X)=\mathbb E(X^2)-[\mathbb E(X)]^2$
