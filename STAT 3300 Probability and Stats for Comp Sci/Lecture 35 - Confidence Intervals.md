---
tags:
  - Notes
  - STAT330
---
# Confidence Intervals
MLE gives us a "point estimate" of the unknown parameter, but $\theta$ probably won't _exactly_ equal $\theta$ due to sampling error $\mathbb P(\theta=\hat{\theta})=0$.
Create a confidence interval to give range of reasonable values for the unknown parameter $\theta$

_Example:_ Polling
Today's poll shows $58\%$ of people favor the new bill. The margin of error is $\pm 3\%$. The confidence interval for the proportion of people that favor the bill is $[0.55,0.61]$

A random interval $[a,b]$ is a $(1-\alpha)100\%$ __confidence interval__ for the parameter $\theta$ if it contains $\theta$ with probability $(1-\alpha)$.
$$
\mathbb P(a\leq \theta\leq b)=1-\alpha
$$
$(1-\alpha)$ is called the confidence interval. When you estimate an unknown parameter $\theta$, it should be accompanied by a confidence interval.
_Interpretation_: We are $[(1-\alpha)\%]$ confident that the $[\text{insert population parameter + context}]$ is between $[\text{insert interval + units}]$.

In this class, we will construct normal distribution based intervals. Suppose we have an estimator $\hat{\theta}$ for unknown parameter $\theta$.
1. $\hat{\theta}$ is unbiased: $\mathbb E(\hat{\theta})=\theta$
2. $\hat{\theta}$ follows a normal distribution
We can standardize $\hat{\theta}$ to get
$$Z=\frac{{\hat{\theta}-\theta}}{\text{SE}(\hat{\theta})}\sim N(0,1)$$
where $\text{SE}(\hat{\theta})=\sqrt{ \text{Var}(\hat{\theta}) }=$ standard deviation of $\hat{\theta}$.

Constructing confidence intervals:
Let $z_{\frac{\alpha}{2}}$ be the $1-\frac{\alpha}{2}$ quantile of the standard normal distribution.
$$\mathbb P\left( -z_{\frac{\alpha}{2}} \leq \frac{{\hat{\theta}-\theta}}{\text{SE}(\hat{\theta})} \leq z_{\frac{\alpha}{2}} \right)=1-\alpha$$
Thus, a $(1-\alpha)100\%$ confidence interval for $\theta$ is
$$\hat{\theta}\pm z_{\frac{\alpha}{2}}\text{SE}(\hat{\theta})$$
Common choices for $\alpha$ are $0.01, 0.05, 0.1$

| $(1-\alpha)100\%$      | 80    | 90    | 95   | 98    | 99    |
| ---------------------- | ----- | ----- | ---- | ----- | ----- |
| $z_{\frac{\alpha}{2}}$ | 1.282 | 1.645 | 1.96 | 2.326 | 2.576 |
We will make confidence intervals for four cases:
1. $\mu$ (population mean)
2. $p$ (population proportion)
3. $\mu_{1}-\mu_{2}$ (difference in population means)
4. $p_{1}-p_{2}$ (difference in population proportions)
Confidence intervals for all 4 of the above cases can be constructed using normal distribution based inference. Follow the same general procedure to construct these intervals.
## Confidence Interval for Mean
### Confidence Interval for the Population Mean
$x_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$ with $\mathbb E(X_{i})=\mu$ and $\text{Var}(X_{i})=\sigma$
First, we estimate $\mu$ using the statistic $\bar{X}$. From CLT, we know
- $\bar{X}\sim N\left( \mu, \frac{\sigma^2}{n} \right)$
- $\text{SE}(\bar{X})=\sqrt{ \text{Var}(\bar{X}) }=\sqrt{ \frac{\sigma^2}{n} }= \frac{\sigma}{\sqrt{ n }}$
A $(1-\alpha)100\%$ confidence interval for $\mu$ is
$$\bar{X}\pm z_{\frac{\alpha}{2}} \frac{\sigma}{\sqrt{ n }}$$
In most cases, the population standard deviation $\sigma$ will be unknown. Replace $\sigma$ with the sample standard deviation $s$.
$$\bar{X}\pm z_{\frac{\alpha}{2}} \frac{s}{\sqrt{ n }}$$

If we want a $95\%$ confidence interval, then
$$
\begin{align}
1-\alpha &= 0.95 \\
\alpha &= 0.05 \\
\frac{\alpha}{2} &= 0.025
\end{align}
$$
$z_{\frac{\alpha}{2}}=z_{0.025}$ is the 0.975th quartile of the $N(0,1)$ distribution. Using the z-table, we get $z_{0.025}=1.96$. The $95\%$ confidence interval for $\mu$ is
$$
\begin{align}
\bar{X} \pm 1.96 \frac{\sigma}{\sqrt{ n }} &\quad\text{when } \sigma \text{ is known} \\
\bar{X} \pm 1.96 \frac{s}{\sqrt{ n }} &\quad\text{when } \sigma \text{ is unknown}
\end{align}
$$

_Example_: A random sample of 50 batteries were taken for a particular brand. For the sample, the mean lifetime is 72.5 hours and variance is 19.3 hours$^2$. Find a 95% confidence interval for the true mean lifetime of batteries from that particular brand.
$$
\begin{align}
X_{i} &= \text{lifetime of battery } i\\
X_{1},\dots,X_{n}&\stackrel{iid}{\sim}f_{X}(x)\\
\text{Estimator} &= \bar{X}\\
\text{Estimate} &= \bar{x}=72.5\\
s^2 &\text{ estimates } \sigma^2\\
s^2&=19.3\\
\bar{X}\pm z_{\frac{\alpha}{2}}&=\frac{5}{\sqrt{ n }}=1.96\\
72.5 &\pm 1.96 \frac{\sqrt{ 19.3}}{\sqrt{ 50 }}\\
72.5 &\pm 1.22\\
(71.28&, 73.72)
\end{align}
$$
I'm 95% confident that the mean lifetime os these batteries is between 71.28 hours and 73.72 hours.
### Selecting Sample Size for Means
- Can choose the sample size $n$ to obtain a desired level of confidence and width for our confidence interval
- Margin of error ($\Delta$) is half the width of the confidence interval margin of error $=\Delta=z_{\frac{\alpha}{2}}\text{SE}(\bar{X})=z_{\frac{\alpha}{2}} \frac{\sigma}{\sqrt{ n }}$
- The bigger the sample size, the smaller the standard error of the estimator, and smaller the size of our interval
To attain a particular margin of error $\Delta$, we need a sample size
$$n \geq \left( \frac{z_{\frac{\alpha}{2}}\sigma}{\Delta} \right)^2$$
## Student's t distribution
If we have a small sample, we can't assume that a sample standard deviation $s$ is an accurate estimator of $\sigma$.
Doing a similar process to deriving a confidence interval, William Gosset derived the T-distribution. He replaced the true but unknown $\hat{\theta}$ by its estimator $se(\hat{\theta})$ and concluded that the __T-ratio__
$$t=\frac{\hat{\theta}-\theta}{se(\hat{\theta})}$$
is the ratio of two random variables and no longer has a Normal distribution.
For the problem of estimating the mean based on $n$ Normal observations $X_{1},\dots,X_{n}$, this was __T-distribution__ with $(n-1)$ _degrees of freedom_.

Using the T-distribution and estimated standard error, we get the confidence interval for the population mean
$$\bar{X}\pm t_{\frac{\alpha}{2}} \frac{se}{\sqrt{ n }}$$
where $t_{\frac{\alpha}{2}}$ is a critical value from the T-distribution with $n-1$ degrees of freedom.

The __degree of freedom__ $v$ is the parameter of T-distribution controlling the shape of the T-density curve. Its meaning is the _dimension_ of a vector used to estimate the variance. Here we estimate $\sigma^2$ by a sample variance
$$\frac{1}{n-1}\sum_{i=1}^{n}(X_{i}-\bar{X})^2$$
and thus, we use a vector
$$X'=(X_{1}-\bar{X},\dots,X_{n}-\bar{X})$$
The initial vector $X=(X_{1},\dots,X_{n})$ has dimension $n$, therefore it has $n$ degrees of freedom. However, when the sample mean $\bar{X}$ is subtracted from each observation, there appears a linear relation among the elements.
$$\sum_{i=1}^{n}(X_{i}-\bar{X})=0$$
We lose 1 degree of freedom due to this constraint. Thus, our vector $X'$ has $(n-1)$ degrees of freedom.
## Confidence Interval for Proportion
In this scenario, we want to estimate the proportion of population belonging to a particular category. Any individual in the population either belongs to the category of interest ("1") or they don't ("0").
Thus, we can think of each random variable $X$ as a Bernoulli distribution with unknown parameter $p$. We ultimately want to estimate and find a confidence interval for $p$.
$$X_{1},\dots,X_{n} \stackrel{iid}{\sim} \text{Bern}(p)$$
First, estimate $p$ using the statistic $\hat{p}=\frac{{\sum X_{i}}}{n}=$ sample proportion
$$
\begin{align}
\mathbb E(\hat{p})=\mathbb E\left( \frac{{\sum_{i=1}^{n}}}{n} \right)=\frac{1}{n}\mathbb E\left( \sum_{i=1}^{i} X_{i} \right)=\frac{1}{n}np=p \\
\text{Var}(\hat{p}) = \text{Var}\left( \frac{\sum X_{i}}{n} \right)=\frac{1}{n^2}\text{Var}\left( \sum X_{i} \right)=\frac{np(1-p)}{n^2}=\frac{p(1-p)}{n} \\
\rightarrow \text{SE}(\hat{p}) = \sqrt{ \text{Var}(\hat{p}) }=\sqrt{ \frac{p(1-p)}{n} }
\end{align}
$$
Since $\hat{p}$ is the mean of the Bernoulli X's, CLT for means applies
$$\hat{p}\approx N\left( p, \frac{p(1-p)}{n} \right)$$
Thus, a $(1-\alpha)100\%$ confidence interval for $p$ is
$$\hat{p} \pm z_{\frac{\alpha}{2}}\sqrt{ \frac{\hat{p}(1-\hat{p})}{n} }$$
---
_Example_: In a random sample of 1000 U.S. adults, 38.8% stated they believed in the existence of ghosts. Find a 90% confidence interval for the population proportion of all U.S. adults who believe in the existence of ghosts.
$$
\begin{align}
X_{i} &= \begin{cases}
1 & \text{ghosts} \\
0 & \text{no ghosts}
\end{cases} \\
X_{1},\dots,X_{n} &\stackrel{iid}{\sim} \text{Bern}(p) \\
\hat{p} &= 0.388 \\
\text{90\% confidence interval}&=1.65 \\
n&=100 \\
 \\
0.388 &\pm 1.65 \sqrt{ \frac{(0.388)(0.612)}{1000} } \\
0.388 &\pm 0.025 \\
&=\boxed{(0.363, 0.413)}
\end{align}
$$
---
How to decide sample size?
- Just as before, we can select the sample size based on how large we want our margin of error to be
$$\text{margin of error}=\Delta=z_{\frac{\alpha}{2}}\text{SE}(\hat{p})=z_{\frac{\alpha}{2}}\sqrt{ \frac{\hat{p}(1-\hat{p})}{n} }$$
- Issue: We haven't taken the sample, so we don't know $\hat{p}$
- Solution: Use $\hat{p}=0.5$ for most conservative sample size
$$\Delta=z_{\frac{\alpha}{2}}\sqrt{ \frac{{0.5\cdot 0.5}}{n} }=z_{\frac{\alpha}{2}}\sqrt{ \frac{0.5^2}{n} }$$
To attain a particular margin of error $\Delta$, we need a sample size
$$n \geq \left( \frac{z_{\frac{\alpha}{2}}\cdot 0.5}{\Delta} \right)^2$$
---
_Example_: Political polls typically use 95% confidence and report margin of errors of 3%: $\hat{p}\pm 0.3$. What sample size do we need for such a poll?
$$
\begin{align}
z &= 1.96 \\
\Delta &= 0.03 \\
n &\geq \left( \frac{0.5 \cdot 1.96}{0.03} \right)^2  \\
&\geq 1067.1111
\end{align}
$$
Thus, we need a sample size of 1068.