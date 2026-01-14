---
tags:
  - Notes
  - STAT330
---
# Parameter Estimation
## Estimation
Start with $X_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$ is _some_ distribution with _some_ parameter(s) $\theta$.
In statistics, $\theta$ is unknown, so we need to _estimate_ it.

An __estimator__ is a statistic, $T(X_{1},\dots,X_{n})$, that is used to learn about an unknown parameter $\theta$.
- "Estimator" refers to the statistic as a function of random variables $X_{1},\dots,X_{n}$
- Estimators usually get hats ($\hat{\theta}$ is an estimator of $\theta$)

An __estimate__ is the observed value of the statistic used to learn about an unknown parameter.
- The term "estimate" refers to the statistic as a function of the observed data $x_{1},\dots,x_{n}$
- It is a numeric value
---
_Example_: $X_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$ with some $\mathbb E(X)=\mu$ (unknown). You observe values $6,7,7,8,9,10$.
- $\hat{\mu}=\bar{X}$ is an estimator of $\mu$
- $\bar{x}=\frac{6+7+7+8+9+10}{6}=7.83$ is an _estimate_ of $\mu$
---
Since the estimator $\hat{\theta}$ is a function of RVs, it is also a RV.
Estimators have their own distribution called the __sampling distribution__ of $\hat{\theta}$.
- The __mean__ of the sampling distribution is $\mathbb E(\hat{\theta})$
- The __standard deviation__ of the sampling distribution is called the "standard error" $=se(\hat{\theta})=\sqrt{ var(\hat{\theta}) }$
- Used in confidence intervals and hypothesis testing
## Properties of Estimators
How do we tell if our estimator is "good"? There are some properties we can look at
- unbiasedness
- consistency
- mean squared error
### Bias
The __bias__ of an estimator $\hat{\theta}$ is $Bias(\hat{\theta})=\mathbb E(\hat{\theta}-\theta)$. An estimator is __unbiased__ if $Bias(\hat{\theta})=0$.
### Consistent
An estimator $\hat{\theta}$ is a __consistent__ estimator of $\theta$ if
$$\lim_{ n \to \infty } \mathbb P(|\hat{\theta}-\theta| > \epsilon)=0$$
Earlier in our notes, we said $\bar{X}$ is an estimator for $\mathbb E(X)=\mu$ and $S^2$ is an estimator for $\text{Var}(X)=\sigma^2$.

_Theorem_:
$\bar{X}$ and $S^2$ are both _unbiased_ and _consistent_ estimators for parameters $\mu$ and $\sigma^2$ respectively.
_Proof_:
Let $X_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$ with $\mathbb E(X_{i})=\mu$ and $\text{Var}(X_{i})=\sigma^2$ 
$$\mathbb E(\bar{X})=\mathbb E\left( \frac{1}{n}\sum X_{i} \right)=\frac{1}{n}\sum \mathbb E(X_{i})=\frac{1}{n}\cdot n\cdot \mu=\mu$$
$$
\mathbb P(|\bar{X}-\mu| > \epsilon) \leq \frac{\text{Var}(\bar{X})}{\epsilon^2}=\frac{\sigma^2}{n\cdot \epsilon^2}\rightarrow 0 \text{ as } n\rightarrow \infty
$$
### Mean Squared Error
A popular metric for comparing different estimators is the __mean squared error (MSE)__. The MSE of an estimator is
$$\text{MSE}(\hat{\theta})=\mathbb E[(\hat{\theta}-\theta)^2]$$
It can be shown that $\text{MSE}(\hat{\theta})=\text{Bias}^2(\hat{\theta})+\text{Var}(\hat{\theta})$.
- This is usually easier to calculate.
Ideally, the MSE is small
---
_Example_: $X_{1},\dots,X_{n}\stackrel{iid}{\sim}N(\mu,\sigma^2)$. We want estimators for $\mu$ and $\sigma^2$. Consider two estimators for $\mu$:
1. $\hat{\mu}_{1}=X_{1}$
2. $\hat{\mu}_{2}=\bar{X}$
Both estimators have sampling distributions that are a normal distribution.
Both estimators are _unbiased_
1. $\mathbb E(X_{1})=\mu\rightarrow \text{Bias}(X_{1}-\mu)=\mathbb E(X_{1})-\mu=\mu-\mu=0$
2. $\mathbb E(\bar{X})=\mu\rightarrow \text{Bias}(\bar{X}-\mu)=\mathbb E(\bar{X})-\mu=\mu-\mu=0$
Compare the MSE of both estimators.
Variances:
1. $\text{Var}(X_{1})=\sigma^2$
2. $\text{Var}(\bar{X})=\frac{\sigma^2}{n}$
MSEs:
1. $\text{MSE}(X_{1})=\text{Bias}^2(X_{1})+\text{Var}(X_{1})=0^2+\sigma^2$
2. $\text{MSE}(\bar{X})=\text{Bias}^2(\bar{X})+\text{Var}(\bar{X})=0^2+\frac{\sigma^2}{n}$
$\text{MSE}(\bar{X})<\text{MSE}(X_{1})$, thus $\bar{X}$ is the "better estimator" for $\mu$
## Statistical Model
We want a model for our sample to use for making inferences. A __statistical model__ is the _joint distribution_ of our sample.
- Remember, the joint distribution for two discrete RVs
$$P_{X,Y}(x,y)=\mathbb P(X=x,Y=y)$$
- If $X,Y$ are independent, the joint distribution can be written as
$$
\begin{align}
P_{X,Y}(x,y) &= \mathbb P(X=x, Y=y) \\
&= \mathbb P(X=x)\cdot \mathbb P(Y=y) \\
&= P_{X}(x)\cdot P_{Y}(y)
\end{align}
$$

Let $X_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$
The joint distribution of our sample is
$$f(x_{1},\dots,x_{n})=\prod_{i=1}^{n}f_{X}(x_{i})$$
We can use the statistical model and data to obtain a single estimate (point estimate) for the parameter(s) in our model
- In statistics, this is called "fitting" the model
- In machine learning, this is called "learning" the model
___
_Example_: Let $X_{i}=$ # of goals scored by the ISU women's soccer team in game $i$.
$$X_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$$
We are interested in the probability the team scores man than 2 goals in a game.

How do we approach solving this problem?
1. Come up with a model for the sample
2. Estimate the parameters of the model
3. Use fitted model to estimate the probability of scoring more than 2 goals

If $X_{i}$= # of goals scored by the soccer team in game $i$ and $X_{i}$'s are discrete RVs, then a reasonable model is the Poisson distribution. The __joint distribution__ is
$$
\begin{align}
f(x_{1},\dots,x_{n}) &= \prod_{i=1}^{n}f_{X}(x_{i}) \\
&= \prod_{i=1}^{n} \frac{e^{-\lambda}\lambda^{\xi}}{x_{i}!} \\
&= \frac{e^{-n\lambda}\lambda^{\sum_{i=1}^{n}x_{i}}}{\prod_{i=1}^{n}x_{i}!}
\end{align}
$$
Since, for Poisson distributions, $\mathbb E(X)=\lambda$, it makes sense to use the estimator $\bar{X}$ for $\lambda$.
Observed values: $0,0,1,0,1,2,2,0,1,1$
My estimate of $\lambda$:
$$
\begin{align}
\bar{x} = \frac{0+0+\dots+1}{10} &= 0.8 = \hat{\lambda} \\ \\

X_{i} \sim \text{Pois}(0.8) \\ \\

\mathbb P(X > 2) &= 1 - \mathbb P(X \leq 2) \\
&= \dots
\end{align}
$$
