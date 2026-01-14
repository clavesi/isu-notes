---
tags:
  - Notes
  - STAT330
---
# Uniform Distribution
## Continuous Distributions
Common distributions for continuous random variables
- Uniform distribution ($X\sim Unif(a,b)$)
- Exponential distribution ($X\sim Exp(\lambda)$)
- Gamma distribution ($X\sim Gamma(\alpha, \lambda)$)
- Normal distribution ($X\sim Normal(\mu, \sigma^2)$)
## Uniform Distribution
If a random variable follows a __uniform distribution__, then the RV has constant probability between values $a$ and $b$.
$$X\sim Unif(a,b)$$
This has the _probability density function_
- $\mathrm{Im}(X)=(a,b)$
- $f_{X}(x)=\begin{cases} \frac{1}{b-a} & \text{for}\ a\leq x \leq b \\  0 & \text{otherwise} \end{cases}$
It is discontinuous and not differentiable at $a$ and $b$

It has the _cumulative distribution function_
$$
F_{X}(t)=\begin{cases}
0 & \text{for}\ t<a\\
\frac{t-a}{b-a} & \text{for}\ a\leq t\leq b\\
1 & \text{for}\ t>b\\
\end{cases}
$$
The _expected value_
$$\mathbb E(X)=\frac{a+b}{2}$$
And the _variance_
$$\text{Var}(X)=\frac{(b-a)^2}{12}$$
## Example
_Example_: A basic (pseudo) random number generator creates realizations of $Unif(0, 1)$ random variables.
$X=$ number obtained from the random number generator
1. What is $\mathrm{Im}(X)$?
	$$[0,1]$$
2. Give the pdf and cdf of $X$
$$
\begin{align}
f_{X}(x) &= \begin{cases} 
  1 & \text{for}\ 0\leq x \leq 1 \\
  0 & \text{otherwise}  \\
\end{cases}\\
F_{X}(t) &= \begin{cases}
0 & t<0 \\
t & 0\leq t\leq 1 \\
1 & t>1
\end{cases}
\end{align}
$$
3. What is the probability that it generates a number greater than 0.85?
$$
\mathbb P(X>0.85)=\int_{0.85}^{1}1dx=(x)\biggr\rvert_{0.85}^{1}=0.15
$$
4. What is the probability that it generates a number between 0.1 and 0.85?
$$
\mathbb P(0.1<X<0.85)=F_{X}(0.85)-F_{X}(0.1)=0.85-0.1=0.75
$$
5. What is the expected value?
$$\mathbb E(X)=\frac{a+b}{2}=\frac{0+1}{2}=\frac{1}{2}$$
6. What is the variance?
$$\text{Var}(X)=\frac{(b-a)^2}{12}=\frac{(1-0)^2}{12}=\frac{1}{12}$$
---
_Example_: Suppose $X$ has a uniform distribution between 5 and 10. Calculate
1. $P(X<7)$
$$\mathbb P(X<7)=\int_{5}^7 \frac{1}{5}dx=\frac{x}{5}\biggr\rvert_{5}^7=\frac{2}{5}$$
2. $P(6<X<7)$
$$
\mathbb P(6<X<7)=\int_{6}^7 \frac{1}{5}dx=\frac{x}{5}\biggr\rvert_{6}^7=\frac{1}{5}
$$