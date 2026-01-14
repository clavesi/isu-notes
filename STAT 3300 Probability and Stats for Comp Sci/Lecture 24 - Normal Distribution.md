---
tags:
  - Notes
  - STAT330
---
# Normal Distribution
The __normal distribution__ is commonly used to model a wide variety of variables (weight, height, temperature, voltage, etc) due to it having "bell-shaped" and symmetric shape
If a random variable $X$ follows a normal distribution
$$X\sim N(\mu,\sigma^2)$$
where $\mu$ is the mean and $\sigma^2>0$ is the variance

This has the _probability density function_
$$f_{X}(X)=\frac{1}{\sqrt{ 2\pi \sigma^2}}e^{-\frac{(x-\mu)^2}{2\sigma^2}} \quad \text{for}\ -\infty<x<\infty$$
It has a _expected value_
$$\mathbb E(X)=\mu$$
And _variance_
$$\text{Var}(X)=\sigma^2$$
Now, the _cumulative distribution function_ is different for this.
$$F_{X}(t)=\int_{-\infty}^{t}f(x)dx\quad \text{(no closed form)}$$
The normal cdf does not have a closed form expression. Thus, we need to use the z-table of __standard normal distribution__ $N(\mu=0, \sigma^2=1)$ to obtain probabilities. This means we need to __standardize__ any normal variable, $X$, into standard normal random variable, $Z$.

To standardize:
Let $X\sim N(\mu,\sigma^2)$. Then,
1. $Z=\frac{X-\mu}{\sigma}$ is a standard normal random variable
2. $Z\sim N(0,1)$ (normal distribution with $\mu=0,\sigma=1$)

_Example_: Suppose $X\sim N(20, 100)$. What is the probability that X is less than 23.5?
Usually, we'd integrate the PDF (too difficult) or plug into the CDF (no closed form). Instead, we standardize $X$ to obtain probabilities using the z-table.
- $Z=\frac{X-\mu}{\sigma}=\frac{X-20}{\sqrt{ 100 }}\sim N(0,1)$
- The standard observation is $z=\frac{x-\mu}{\sigma}=\frac{23.5-20}{\sqrt{ 100 }}=0.35$
- $\mathbb P(X<23.5)=\mathbb P(Z<0.35)=0.6368$ (obtain from z-table)
## Standard Normal Distribution
Suppose a random variable $X$ follows a $N(\mu,\sigma^2)$ distribution. Then, $Z=\frac{X-\mu}{\sigma}$ follows a __standard normal distribution__
$$Z\sim N(0,1)$$
This has the _probability density function_
$$f_{Z}(z)=\frac{1}{\sqrt{ 2\pi }}e^{-\frac{z^2}{2}}\quad \text{for}\ -\infty<z<\infty$$
It has a _expected value_
$$\mathbb E(Z)=\mathbb E\left( \frac{X-\mu}{\sigma} \right)=\frac{\mathbb E(X)-\mu}{\sigma}=\frac{\mu-\mu}{\sigma}=0$$
And _variance_
$$\text{Var}(Z)=\text{Var}\left( \frac{X-\mu}{\sigma} \right)=\text{Var}\left( \frac{X}{\sigma} - \frac{\mu}{\sigma} \right)=\text{Var}\left( \frac{X}{\sigma} \right)=\frac{1}{\sigma^2}\text{Var}(X)=\frac{\sigma^2}{\sigma}=1$$
Again, the _cumulative distribution function_ is different
$$F_{Z}(t)=\int_{-\infty}^{t}f_{Z}(z)dz=\phi(t)\quad \text{(no closed form)}$$
- This is often called the error function
- Just like the normal cdf, the standard normal cdf does not have a closed form expression.
- The cdf of $N(0,1)$ random variable is denoted by $\phi(t)$ (or more commonly $\phi(z)$).
- The values of the cdf, $\phi(z)$, are found in the standard normal table (z-table)
## Z-table (Standard Normal Table)
The Z-table gives the proportion of normal curve less than a particular z-score
- Gives the left-hand area (shaded region)
- This is the same as the percentile value for z
- Can be referred to as areas, proportions, or percentiles
- Denoted $\mathbb P(Z<z)$
![[normalzless35.png|$\mathbb P(Z\leq 0.35)$]]

- $z$ values range from -3.99 to 3.99 on the z-table
- _Row_ - ones and tenths place for $z$
- __Column__ - hundredths place for $z$
- $\mathbb P(Z<z)$ is found inside the z-table

| z   | 0.0    | 0.1    | 0.02   | 0.03   | 0.04   | 0.05   | 0.06   |
| --- | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| 0.0 | 0.500  | 0.5040 | 0.5080 | 0.5120 | 0.5160 | 0.5199 | 0.5239 |
| 0.1 | 0.5398 | 0.5438 | 0.5478 | 0.5517 | 0.5557 | 0.5199 | 0.5636 |
| 0.2 | 0.5783 | 0.5832 | 0.5871 | 0.5910 | 0.5948 | 0.5987 | 0.6026 |
| 0.3 | 0.6179 | 0.6217 | 0.6255 | 0.6293 | 0.6331 | 0.5368 | 0.6406 |
| 0.4 | 0.6554 | 0.6591 | 0.6628 | 0.6664 | 0.6700 | 0.6736 | 0.6772 |

So, let's look for $z=0.35$

| z     | 0.0    | 0.1    | 0.02   | 0.03   | 0.04   | __0.05__     | 0.06   |
| ----- | ------ | ------ | ------ | ------ | ------ | ------------ | ------ |
| 0.0   | 0.500  | 0.5040 | 0.5080 | 0.5120 | 0.5160 | 0.5199       | 0.5239 |
| 0.1   | 0.5398 | 0.5438 | 0.5478 | 0.5517 | 0.5557 | 0.5199       | 0.5636 |
| 0.2   | 0.5783 | 0.5832 | 0.5871 | 0.5910 | 0.5948 | 0.5987       | 0.6026 |
| _0.3_ | 0.6179 | 0.6217 | 0.6255 | 0.6293 | 0.6331 | ___0.5368___ | 0.6406 |
| 0.4   | 0.6554 | 0.6591 | 0.6628 | 0.6664 | 0.6700 | 0.6736       | 0.6772 |
## Examples
Suppose $Z\sim N(0,1)$
1. $\mathbb P(Z<1)$
$$\mathbb P(Z<1)=\int_{-\infty}^{1}f_{Z}(z)dt=\phi(1)=0.8413$$
2. $\mathbb P(Z\geq-2.31)$
$$
\begin{align}
\mathbb P(Z>-2.31) &= 1 - \mathbb P(Z\leq-2.31) \\
&= 1-\phi(-2.31) \\
&= 1-.0104 \\
&= 0.9896
\end{align}
$$
3. $\mathbb P(0\leq Z\leq1)$
$$
\begin{align}
\mathbb P(0<Z<1) &= \phi(1)-\phi(0) \\
&= 0.8413-0.5 \\
&= 0.3413
\end{align}
$$
4. $\mathbb P(|Z|\geq 2)$
$$
\begin{align}
\mathbb P(|Z|\geq 2) &= \mathbb P(Z\geq 2)+\mathbb P(Z\leq-2) \\
\mathbb P(Z\leq-2) &= \phi(-2)=0.0228 \\
2\cdot 0.0228 &= 0.0456 \quad\text{because the curve is symmetric} \\
\text{or} \\
\phi(-2)+(1-\phi(2))
\end{align}
$$
5. Suppose $X\sim N(1,2)$ and we want to find $\mathbb P(1\leq X\leq 2)$
$$
\begin{align}
\mathbb P(1\leq X\leq2) &= \mathbb P\left( \frac{1-1}{\sqrt{2}} \leq \frac{X-\mu}{\sigma} \leq \frac{2-1}{\sqrt{ 2 }} \right) \\
&= \mathbb P(0\leq Z \leq 0.71) \\
&= \phi(.71)-\phi(0) \\
&= 0.7611 - 0.5 \\
&= 0.2611
\end{align}
$$