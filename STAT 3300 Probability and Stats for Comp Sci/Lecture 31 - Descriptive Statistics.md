---
tags:
  - Notes
  - STAT330
---
# Descriptive Statistics
## Statistics
A __statistic__, $T(X_{1},\dots,X_{n})$ is a function of random variables.
- Start with taking a simple random sample (SRS) of size $n$ from some population/distribution. $X_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$
- We can then obtain _statistics_ based on $X_{1},\dots,X_{n}$
- Since a statistic is a function $T(\cdot)$ of random variables, the statistic is also a random variable.
- Thus, the statistic will have its own distribution called the __sampling distribution of the statistic__ (more on this later!)

The __observed statistics__, $T(x_{1},\dots,x_{n})$ is the statistic function with observed values plugged in.
- __Descriptive statistics__: Describing what our sample data looks like (graphically or numerically)
- __Inferential statistics__: Use the statistic to infer/learn about the "true" distribution, $f_{X}(x)$, that generated the data

Note:
- Use capital letters $(X,\bar{X},S^2,\text{etc})$ to represent random variables.
- Use small letters $(x, \bar{x},s^2,\text{etc})$ to represent observations and observed statistics
## Mean and Variance
Let $X_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$ where $\mathbb E(X_{i})=\mu$ and $\text{Var}(X_{i})=\sigma^2$
- __Sample mean__ is defined as $$\bar{X}_{n}=\frac{1}{n}\sum_{i=1}^{n}X_{i}$$ and estimates the population mean $\mu$
- __Sample variance__ is defined as $$S^2=\frac{1}{n-1}\sum_{i=1}^{n}(X_{i}-\bar{X}_{n})^2$$ and estimates the population variance $\sigma^2$.
	- An estimate of the variance $\text{Var}(X)=\mathbb E[(X-\mathbb E(X)^2)]$ can be found as $\frac{1}{n}\sum_{i=1}^{n}(X_{i}-\bar{X})^2$
	- Typically, $n$ in the above denominator is replace with $n-1$ to get $S^2$ (more on this later)
- __Sample standard deviation__ is $S=\sqrt{ S^2 }$
Note: The quantities above are RVs since they are functions of RVs $X_{1},\dots,X_{n}$.

To obtain the __observed sample mean__ and __observed sample variance__, plug in observed data values $(x_{1},\dots,x_{n})$ into sample mean and variance formulas
$$
\begin{align}
\bar{x}_{n} &= \frac{1}{n}\sum_{i=1}^{n}x_{i} \\
s^2 &= \frac{1}{n-1} \sum_{i=1}^{n}(x_{i} - \bar{x}_{n})^2 \\
s &= \sqrt{ s^2 }
\end{align}
$$
Note: The quantities above are NOT random variables since you have plugged in data values. They are values such as 2.4, 100, etc..
## Quantiles
The __qth quantile__ of a distribution, $f_{X}(x)$, is a value of $x$ such that $\mathbb P(X<x)\leq q$ and $\mathbb P(X>x)\leq 1-q$.
This is also called the __100 $\cdot$ qth percentile__.

$Q_{1}=0.25^{th}$ quantile
$Q_{2}=0.5^{th}$ quantile (median)
$Q_{3}=0.75^{th}$ quantile

The __quantile function__ is defined as
$$F_{X}^{-1}(q)=\text{inf}\{x : F_{X}(x)\geq q\}$$
	The infimum (inf) is roughly minimum. It's more complicated, but is essentially equivalent in this case.
The __median__ is the 0.5th quantile (or 50th percentile) and can be written as $F_{X}^{-1}(0.5)$.
The __sample median__ is calculated by:
1. Order sampled values in increasing order: $X_{(1),\dots,X_{(n)}}$
	- If $n$ is odd, take the middle value, and median = $X_{\left\lceil  \frac{n}{2}  \right\rceil}$
	- If $n$ is even, average the two middle values and median = $\frac{X_{\frac{n}{2}}-X_{\frac{n}{2}+1}}{2}$
Note: Since the above values are functions of RVs, they are RBs. Obtain the __observed sample median__ by plugging in the observed values $x_{1},\dots,x_{n}$ from data.

Other sample quantiles we are typically interested in are $Q_1$ and $Q_{3}$.
There are many ways to calculate quantiles. Our method for a general qth sample quantile is
1. Compute $(n+1)\cdot q$
	- If this value is an integer, use $(n+1)q^{th}$ order value
	- Else, use the average of the 2 surrounding values
---
_Example_: A sample $X_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$ was taken where $X_{i}=$ CPU time for a randomly chosen task. The ordered observed values are $(15,34,35,36,43,48,49,62,70,82 \ (\text{secs})$
Sample mean: $\bar{x}_{10}=\frac{1}{10}(15+34+\dots+82)=47.4$ secs
Sample variance: $s^2=\frac{1}{9}[(15-47.4)^2+\dots+(92-47.4)^2]=384.04$. $s=\sqrt{ 384.04 }$
Sample median: $\hat{med}=\frac{X_{5}+X_{6}}{2}=\frac{43+48}{2}=45.5$
$\hat{Q_{1}}=(n+1)q=11(.25)=2.75=\frac{X_{2}+X_{3}}{2}=34.5$
$\hat{Q_{3}}=\frac{X_{8}+X_{9}}{2}=\frac{62+70}{2}=66$
---
Right now, we're only using these statistics to describe the sample of CPU speeds.
- sample mean and median ($Q_{2}$) tell us "typical" values
- sample variance tells us how "spread out" / how variable the data are
- $Q_{1}$ and $Q_{3}$ "rank" where values fall in our sample
## Mode, Range, IQR
Other common descriptive statistics to describe the data:
- __Mode__: The most frequent value in our sample. Can have multiple modes in data set
- __Range__: $\text{Max}-\text{Min}=X_{(n)}-X_{(1)}$ and describes the "total" variability of the data
- __Interquartile Range (IQR)__: $Q_{3}-Q_{1}$ and describes the variability of the middle 50% of data.

With all the different options, how do we choose which ones to use?
- It depends on your data set

Statistics that are not affected by extreme values are called __robust statistics__.

_Example_: Compare incomes before Jeff Bezos became obscenely rich and after.

| Stats     | Pre-Bezos | Post-Bezos      | Robust? |
| --------- | --------- | --------------- | ------- |
| Mean      | $60k      | way bigger      | No      |
| Median    | $60k      | slightly bigger | Yes     |
| Std. Dev. | $10k      | way bigger      | No      |
| IQR       | $25k      | slightly bigger | Yes     |