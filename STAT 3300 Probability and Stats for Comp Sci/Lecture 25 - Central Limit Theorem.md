---
tags:
  - Notes
  - STAT330
---
# Central Limit Theorem
Suppose $X_{1},X_{2},\dots,X_{n}$ are iid random variables. For $i=1,\dots,n$
$$X_{i} \stackrel{\text{iid}}{\sim} \text{distribution}$$
Any function of $\{ X_{i} \}$ is also a random variable. Specifically,
- $S_{n}=\sum_{i=1}^{n}X_{i}$ is a random variable (with some distribution)
- $\overline{X_{n}}=\frac{\sum_{i=1}^{n}X_{i}}{n}$ is a random variable (with some distribution)
For large sample size $n$, the distribution of $S_{n}$ and $\overline{X}$ both follow normal distributions!
$$\frac{S_n-\mathbb E(S_{n})}{\sqrt{ \text{Var}(S_{n}) }}\stackrel{\text{converges}}{\longrightarrow} N(0,1)$$
Even without knowing the distribution of $\{ X_{i} \}$, we can calculate probabilities for sums and averages using the normal distribution.
Sums and averages of RVs from _any_ distribution have approximately normal distributions for large sample sizes ($n\geq 30$)

The __Central Limit Theorem (CLT)__
Suppose $X_{1},X_{2},\dots,X_{n}$ are iid random variables with $\mathbb E(X_{i})=\mu$ and $\text{Var}(X_{i})=\sigma^2$ for $i=1,\dots,n$
Define:
1. sample mean: $\overline{X_{n}}=\frac{\sum_{i=1}^{n}X_{i}}{n}$
2. sample sum: $S_{n}=\sum_{i=1}^{n}X_{i}$
Then, for large n,
$$
\begin{align}
\overline{X_{n}} &\approx N\left( \mu, \frac{\sigma^2}{n} \right) \\
S_{n} &\approx N(n\mu,n\sigma^2)
\end{align}
$$
## CLT for Means
For large $n$
$$\overline{X_{n}} \approx N\left( \mu, \frac{\sigma^2}{n} \right)$$
How do you calculate probabilities involving $\overline{X_{n}}$?
We standardize $\overline{X_{n}}$ to turn it into a standard normal random variable $Z$ and use the Z-table
Standardize any normal random variable by subtracting its mean, and dividing by its standard deviation.
$$
\begin{align}
Z &= \frac{\overline{X_{n}}-\mu}{\frac{\sigma}{\sqrt{ n }}} \\
Z &\sim N(0,1)
\end{align}
$$
_Example_: $\mathbb P(a<\overline{X_{n}}<b)=?$
$$
\begin{align}
\mathbb P(a<\overline{X_{n}}<b) &= \mathbb P\left( \frac{a-\mu}{\frac{\sigma}{\sqrt{ n }}}< \frac{\overline{X_{n}}-\mu}{\frac{\sigma}{\sqrt{ n }}} < \frac{b-\mu}{\frac{\sigma}{\sqrt{ n }}} \right) \\
&= \mathbb P\left( \frac{a-\mu}{\frac{\sigma}{\sqrt{ n }}} < Z< \frac{b-\mu}{\frac{\sigma}{\sqrt{ n }}} \right) \\
&= \mathbb P\left( Z < \frac{b-\mu}{\frac{\sigma}{\sqrt{ n }}} \right) - \mathbb P\left(Z< \frac{(a-\mu)}{\frac{\sigma}{\sqrt{ n }}} \right) \\
&= \phi\left( \frac{b-u}{\frac{\sigma}{\sqrt{ n }}} \right) - \phi\left( \frac{a-\mu}{\frac{\sigma}{\sqrt{ n }}} \right)
\end{align}
$$
## CLT for Sums
For large $n$
$$S_{n} \approx N(n\mu,n\sigma^2)$$
Standardize $S_{n}$ by subtracting its mean and dividing by its standard deviation
$$
\begin{align}
Z &= \frac{S_{n}-n\mu}{\sqrt{ n\sigma^2 }}=\frac{S_{n}-n\mu}{\sigma \sqrt{ n }}\\
Z &\sim N(0,1)
\end{align}
$$
Then, use the Z-table to obtain desired probabilities
_Example_: 
$$
\begin{align}
\mathbb P(S_{n}<a) &= \mathbb P\left( \frac{S_{n}-n\mu}{\sigma \sqrt{ n }} < \frac{a-n\mu}{\sigma \sqrt{ n }}\right) \\
&= \mathbb P\left( Z< \frac{a-n\mu}{\sigma \sqrt{ n }} \right) \\
&= \phi\left( \frac{a-n\mu}{\sigma \sqrt{ n }} \right)
\end{align}
$$
## Examples
_Example_: The time you spend waiting for the bus each day has a uniform distribution between 2 minutes and 5 minutes. Suppose you wait for the bus every day for a month (30 days).
1. Let $X_{i}=$ time spent waiting for the bus on the $i$ day for $i=1,\dots,30$
	1. What is the distribution of each $X_{i}$?
		$X_{i}\sim Unif(2,5)$
	2. What is the expected value and variance?
		$\mathbb E(X_{i})=\frac{5+2}{2}=3.5$
		$\text{Var}(X_{i})=\frac{(5-2)^2}{12}=0.75$
2.  Let $\overline{X_{n}}$ be the average time spent waiting for the bus per day over the month. What is the (approximate) probability that the average time you spent waiting for the bus per day is less than 4 min?
	$\overline{X_{n}}=\frac{\sum_{i=1}^{n}X_{i}}{n}=\frac{\sum_{i=1}^{30}X_{i}}{30}$ 
	We  want $\mathbb P(\overline{X_{30}}<4)$
	First we know, from the CLT, $\overline{X_{30}}\approx N(3.5,0.025)$, so we use the normal distribution
$$
\begin{align}
\mathbb P(\overline{X_{30}}<4) &= \mathbb P\left( Z<\frac{4-3.5}{0.158} \right) \\
&= \mathbb P(Z<3.16) \\
&= \phi(3.16) \\
&= 0.9992
\end{align}
$$
3. How much time do you expect to spend waiting for the bus in total for a month?
	Let $S_{30}=$ the total time spent waiting in the month
	$S_{30}=\sum_{i=1}^{30}X_{i}$
	$\mathbb E(S_{30})=30\mu=30\cdot 3.5=105\ \text{mins}$
4. What is the (approximate) probability that you spend more than 2 hours waiting for a bus in total for a month?
	Let $S_{30}=$total time spent waiting in the month
	From the CLT, $S_{30}\approx N(105,22.5)$
$$
\begin{align}
\mathbb P(S_{30}>120) &= \mathbb P\left( Z> \frac{120-105}{\sqrt{ 22.5 }} \right) \\
&= \mathbb P(Z>3.16) \\
&= 1 - \phi(3.16) \\
&= 0.0008
\end{align}
$$
---
_Example_: Suppose an image has an expected size 1 megabyte with a standard deviation of 0.5 megabytes. A disk has 330 megabytes of free space. Is this disk likely to be sufficient for 300 independent images?
Let $X_{i}=$ the size of a random image
We have $E(X_{i})=1$ and $\text{Var}(X_{i})=0.5^2=0.25$
Let $S_{300}=$ total size of 300 images
$S_{300}=\sum_{i=1}^{300}X_{i}$ where $X_{i}\stackrel{\text{iid}}{\sim}f_{X}(x)$
The CLT says $S_{300} \approx N(300,75)$
We want $\mathbb P(S_{300}<330)$
$$
\begin{align}
\mathbb P(S_{300}<330) &=  \mathbb P(\frac{S_{300}-300}{\sqrt{ 75 }} < \frac{330-300}{\sqrt{ 75 }})\\
&= \mathbb P\left( Z< \frac{330-300}{\sqrt{ 75 }} \right) \\
&= \mathbb P(Z<3.46) \\
&= \phi(3.46) \\
&=0.9997
\end{align}
$$
---
_Example_: An astronomer wants to measure the distance $d$ from the observatory to a star. The astronomer plans to take $n$ measurements of the distance and use the sample mean to estimate the true distance. From past records of these measurements the astronomer knows the standard deviation of a single measurement is 2 parsecs. How many measurements should the astronomer take so that the chance that his estimate differs by $d$ by more than 0.5 parsecs is at most 0.05?
Let $X_{i}=$ the $i$ measurement
We assume $X_{1},X_{2},\dots,X_{n} \stackrel{\text{iid}}{\sim}f_{X}(x)$
Where $\mathbb E(X_{i})=d$ and $\text{Var}(X_{i})=4$
Let $\overline {X_{n}}=\frac{\sum_{i=1}^{n}X_{i}}{n}$
We want to find $n$ such that $\mathbb P(|\overline{X_{n}}-d|>0.5)\leq 0.05$
First, from the CLT, $\overline{X_{n}}\approx N\left( d, \frac{4}{n} \right)$
Second, it's easier to rewrite the probability as $\mathbb P(|\overline{X_{n}}-d|<0.5)\geq 0.95$
Thus, we have
$$
\begin{align}
\mathbb P(|\overline{X_{n}}|<0.5)\geq 0.95 &=\mathbb P(-0.5<\overline{X_{n}}-d<0.5)\geq 0.95 \\
&=\mathbb P\left( -\frac{0.5}{\frac{2}{\sqrt{ n }}}< \frac{\overline{X_{n}}-d}{\frac{2}{\sqrt{ n }}} < \frac{0.5}{\frac{2}{\sqrt{ n }}} \right)\\
&= \mathbb P\left( -\frac{0.5}{\frac{2}{\sqrt{ n }}}<Z< \frac{0.5}{\frac{2}{\sqrt{ n }}} \right)\geq 0.95
\end{align}
$$
This implies
$$\mathbb P\left(Z< \frac{0.5}{\frac{2}{\sqrt{ n }}} \right)\geq 0.975$$
If we do a reverse look up, we find $\phi^{-1}(0.975)=1.96$. So:
$$
\frac{0.5}{\frac{2}{\sqrt{ n }}}=1.96\Rightarrow n=\left( \frac{2(1.96)}{0.5} \right)^2=61.46
$$
Thus, the astronomer should take $n=62$