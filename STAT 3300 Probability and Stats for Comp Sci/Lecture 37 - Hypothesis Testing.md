---
tags:
  - Notes
  - STAT330
---
# Hypothesis Testing
We will look at tests for
1. $\mu$
2. $p$
3. $\mu_{1}-\mu_{2}$
4. $p_{1}-p_{2}$

A statistical __hypothesis__ is a statement about a parameter $\theta$.

There are 2 competing hypothesis in a testing problem:
- __Null Hypothesis__ ($H_{0}$): the default/pre-data view about the parameter.  It's the assumed value for $\theta$
- __Alternative Hypothesis__ ($H_{A}$): usually what you want your data/study to show
_Note_: These two have to be disjoint. The value is either in the "null space" or "alternative space"
---
_Example_: I have a coin and I'm interested in the probability of flipping a "head". I flip a coin 100 times and record the number of heads obtained.
$$
\begin{align}
X &= \text{\# of heads} \\
X &\sim \text{Bin}(n=100,\ p)
\end{align}
$$
where $p=\mathbb P(\text{heads})$ is unknown.
By default, we assume the coin is fair and $p=0.5$ (null hypothesis). Our Alternative hypothesis should contradict the null hypothesis.
Hypotheses:
- $H_{0}:p=0.5$ (coin is fair)
- $H_{A}:p\neq 0.5$ (coin is unfair)

Data: Out of 100 flips, I get 71 heads. $\hat{p}=0.71$
The idea behind hypothesis testing:
- Assume $H_{0}$ is true until our data tells us otherwise
- Ask ourselves "what is the probability of getting 71 heads if the null hypothesis is true (coin is fair)?" $\longrightarrow$ $p=0.000032$ (called the __p-value__)
- There is a 0.000032 probability that we observed our data if the null hypothesis that the coin is fair is true.
	- Now we have evidence against the null hypothesis and in favor of the alternative hypothesis.
---
## General Hypothesis Testing Procedure
We will look at 4 different hypothesis testing scenarios. Their null hypotheses are as follows:
- $H_{0}:\mu=\#$
- $H_{0}:p=\#$
- $H_{0}:\mu_{1}-\mu_{2}=\#$
- $H_{0}:p_{1}-p_{2}=\#$
The above all follow the same general hypothesis testing procedure.

1. Determine the Null and Alternative Hypotheses:
$$
\begin{align}
H_{0} : \theta&=\# \\
H_{A} : \theta &< \# \\
&> \\
&\neq
\end{align}
$$
2. Gather data and calculate a __test statistic__ under the assumption that $H_{0}$ is true. Test statistic has the general form
$$Z=\frac{{\hat{\theta}-\#}}{se(\hat{\theta})}$$
3. Calculate the __p-value__. Use p-value to determine whether you have enough evidence to reject the null hypothesis.
	- small p-value $\rightarrow$ $H_{0}$ unlikely $\rightarrow$ Reject $H_{0}$
	- large p-value $\rightarrow$ No evidence against $H_{0}$
## Calculating p-values
The __p-value__ is the probability of observing your test statistic or _more extreme_ if the null hypothesis ($H_{0}$) is true. _More extreme_ can be bigger, smaller, or both depending on the sign in the alternative hypothesis $H_{A}$.
- Small p-value indicates a small probability of seeing your data if $H_{0}$ is true. The data is evidence against $H_{0}$ (Reject $H_{0}$)
- Large p-value indicates a large probability of seeing your data if $H_{0}$ is true. No evidence against $H_{0}$ (Do Not Reject $H_{0}$)
- p-value is often _wrongly_ interpreted as the probability of the null hypothesis. (DO NOT MAKE THIS MISTAKE)

By the central limit theorem, the estimator follows a normal distribution. Standardizing the estimator gives us the test statistic $Z$, which follows $N(0,1)$ distribution.
- Obtain p-value from the z-table as left-hand area, right-hand area, or both (depending on sign in $H_{A}$)

__Left-sided__ Hypothesis Test
$H_{0}: \theta = \#$
$H_{A}: \theta < \#$
$Z= \frac{\hat{\theta}-\#}{se(\hat{\theta})}$

__Right-sided__ Hypothesis Test
$H_{0}: \theta = \#$
$H_{A}: \theta > \#$
$Z= \frac{\hat{\theta}-\#}{se(\hat{\theta})}$

__2-sided__ Hypothesis Test
$H_{0}: \theta = \#$
$H_{A}: \theta \neq \#$
$Z= \frac{\hat{\theta}-\#}{se(\hat{\theta})}$
## Types of Errors
In the testing framework, it is possible to make errors that are inherent to the testing procedure (not calculation mistakes).
- Type I Error (wrongly reject $H_{0}$) $\rightarrow \mathbb P(\text{Type I error})=\alpha$
- Type II Error (wrongly fail to reject $H_{0}$) $\rightarrow \mathbb P(\text{Type II error})=\beta$
_Note_:
- $\alpha$ (significance level) can be viewed as a cut-off for how small the p-value needs to be to reject $H_{0}$. Reject $H_{0}$ if p-value $<\alpha$ ($\alpha$ set before conducting the test).
- In this class, we use a strength of evidence argument without a "cut-off" for p-value.

|      Null Hypothesis       |                                                                                              Test Statistic                                                                                               | Reference Distribution |
| :------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------: |
|       $H_{0}:\mu=\#$       |                                                                                $Z=\frac{\bar{X}-\#}{\frac{s}{\sqrt{ n }}}$                                                                                |    $Z \sim N(0,1)$     |
|        $H_{0}:p=\#$        |                                                                           $Z = \frac{\hat{p}-\#}{\sqrt{ \frac{\#(1-\#)}{n} }}$                                                                            |    $Z \sim N(0,1)$     |
| $H_{0}:\mu_{1}-\mu_{2}=\#$ |                                                        $Z=\frac{(\bar{X}_{1}-\bar{X}_{2})-\#}{\sqrt{\frac{s_{1}^2}{n_{1}}+\frac{s_{2}^2}{n_{2}}}}$                                                        |    $Z \sim N(0,1)$     |
|   $H_{0}:p_{1}-p_{2}=\#$   | $Z = \frac{(\hat{p}_{1}-\hat{p}_{2})-\#}{\sqrt{ \hat{p}_{pool}(1-\hat{p}_{pool}) }\sqrt{ \frac{1}{n_{1}}+\frac{1}{n_{2}} }}$ where $\hat{p}_{pool}=\frac{n_{1}\hat{p}_{1}+n_{2}\hat{p}_{2}}{n_{1}+n_{2}}$ |    $Z \sim N(0,1)$     |
## Examples
_Example_: Tax Fraud
Historically, IRS taxpayer compliance audits have revealed that about 5% of individuals do things on their tax returns that invite criminal prosecution.
A sample of $n=1000$ tax returns produces $\hat{p}=0.061$ as an estimate of the fraction of fraudulent returns. Does this provide a clear signal of change in the tax payer behavior?
1. State the hypotheses
	$H_{0}: p = 0.05$
	$H_{A}: p \neq 0.05$
2. The _test statistic_ will be obtained from
$$
Z = \frac{\hat{p}-\#}{\sqrt{ \frac{\#(1-\#)}{n} }} = \frac{\hat{p} - 0.05}{\sqrt{ \frac{0.05(0.95)}{n} }}
$$
	Under the null hypothesis, $Z$ follows a $N(0,1)$ distribution. Plugging in our data values, we get the test statistic
	$$z = \frac{0.061-0.05}{\frac{0.5(.95)}{1000}}=1.59$$
3. Since we have a $\neq$ in the $H_{A}$, the p-value is obtained from both the left-hand and right-hand area of the normal curve
$$
\begin{align}
\text{p-value} &= \mathbb P(|Z| \geq 1.59) \\
&= \mathbb P(Z<-1.59) + \mathbb P(Z>1.59) \\
&= 2 \cdot \mathbb P(Z < -1.59) \\
&= 2 \cdot 0.0559 \\
&= 0.1118
\end{align}
$$
	This is not a very small p-value. We therefore only have very weak evidence against $H_{0}$. Thus, we do not reject the null hypothesis. There is not much evidence of change in tax payer behavior.
---
_Example_: Disk Drive
$n_{1}=30$ and $n_{2}=40$ disk drives of 2 different designs were tested under conditions of "accelerated" stress and times to failure recorded:

| Standard Design          | New Design                    |
| ------------------------ | ----------------------------- |
| $n_{1}=30$               | $n_2=40$                      |
| $x_{1}=1205 \text{ hr}$  | $\bar{x}_{2}=1400 \text{ hr}$ |
| $s_{1} = 1000\text{ hr}$ | $s_{2}=900 \text{ hr}$        |
Does this new design have a larger mean time to failure under "accelerated" stress?? In other word, is the new design better?
1. State the hypotheses
	$H_{0}: \mu_{1}=\mu_{2} \Longrightarrow \mu_{1}-\mu_{2}=0$
	$H_{A}: \mu_{1} < \mu_{2}$
2. The test statistic will be obtained from
$$Z = \frac{(\bar{X}_{1} - \bar{X}_{2})-0}{\sqrt{ \frac{s_{1}^2}{n_{1}} + \frac{S_{2}^2}{n_{2}} }}$$
	Under the null hypothesis, $Z$ follows a $N(0,1)$ distribution. Plugging in our data values, we get the test statistic
$$z = \frac{(1205-1400)-0}{\sqrt{ \frac{1000^2}{30}+\frac{900^2}{40} }}=-0.84$$
3. Since we have a $<$ in the $H_{A}$, the p-value is obtained from the left-hand area of the normal curve.
$$
\begin{align}
\text{p-value} &= \mathbb P(Z < -0.84) \\
&= 0.2005
\end{align}
$$
	This is not a small p-value. We therefore only have very weak evidence against $H_{0}$. Thus, we do not reject the null hypothesis in favor of the alternative hypothesis. There is not significant evidence that the new design is better.
---
_Example_: Queuing System
Suppose we have 2 queuing systems A and B. We'd like to know whether system A has a higher probability of having an available server in the long run than system B. The simulation data for the 2 servers is shown below:

| System A                      | System B                       |
| ----------------------------- | ------------------------------ |
| $n_{1}=500 \text{ runs}$      | $n_{2}=1000 \text{ runs}$      |
| $\hat{p}_{1}=\frac{303}{500}$ | $\hat{p}_{2}=\frac{551}{1000}$ |
where $\hat{p}$ is the proportion runs with available servers at $t=2000$.
1. State the hypotheses
	$H_{0}: p_{1}-p_{2}=0$
	$H_{A}: p_{1}-p_{2} > 0$
2. The test statistic will be obtained from
$$
Z = \frac{(\hat{p}_{1}-\hat{p}_{2})-0}{\sqrt{ \hat{p}_{pool}(1-\hat{p}_{pool}) }\sqrt{ \frac{1}{n_{1}}+\frac{1}{n_{2}} }}
$$
	Under the null hypothesis, $Z$ follows a $N(0,1)$ distribution. Next, calculate $\hat{p}_{pool}$ to plugin into the denominator of the test statistic.
$$\hat{p}_{pool}=\frac{n_{1}\hat{p}_{1}+n_{2}\hat{p}_{2}}{n_{1}+n_{2}}=\frac{303+551}{500+1000}=0.569$$
	Plugging in our data values, we get the test statistic
	$$
	z = \frac{(0.606-0.551)-0}{\sqrt{ 0.569(1-0.569) }\sqrt{ \frac{1}{500}+\frac{1}{1000} }}=2.03
	$$
	3. Since we have a $>$ in the $H_{A}$, the p-value is obtained from the right-hand area of the normal curve.
$$
\begin{align}
\text{p-value} &= \mathbb P(Z > 2.03) \\
&= 1 - \mathbb P(Z<2.03) \\
&=1-0.9788 \\
&= 0.0212
\end{align}
$$
	This is a small p-value. We therefore have strong evidence against $H_{0}$. Thus, we reject the null hypothesis in favor of the alternative hypothesis. There is strong evidence that system A has a higher probability of having an available server than system B.