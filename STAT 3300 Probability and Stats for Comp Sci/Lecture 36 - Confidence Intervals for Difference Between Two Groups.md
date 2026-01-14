---
tags:
  - Notes
  - STAT330
---
# Confidence Intervals for Difference Between Two Groups
In the previous lecture, we learned how to build a confidence interval to estimate an unknown population parameter $\theta$
$$\hat{\theta}\pm z_{\frac{\alpha}{2}}\text{SE}(\hat{\theta})$$
Now, we'll learn how to build a confidence interval to estimate the _difference_ between 2 population parameters
- Compare group 1 and group 2 with parameters $\theta_{1}$ and $\theta_{2}$ respectively
- Build a confidence interval for unknown $\theta_{1}-\theta_{2}=\theta^*$
$$\hat{\theta}_{1}-\hat{\theta}_{2} \pm z_{\frac{\alpha}{2}}\text{SE}(\hat{\theta}_{1}-\hat{\theta}_{2})$$
## CI for Difference in Means
- Group 1 has unknown population mean $\mu_{1}$
- Group 2 has unknown population mean $\mu_{2}$
- Build a confidence interval to estimate $\mu_{1}-\mu_{2}$

Estimate $\mu_{1}-\mu_{2}$ with $\bar{X}_{1}-\bar{X}_{2}$
$$\mathbb E(\bar{X}_{1}-\bar{X}_{2})=\mu_{1}-\mu_{2}$$
$$\text{Var}(\bar{X}_{1}-\bar{X}_{2})=\frac{\sigma^2_{1}}{n_{1}}+\frac{\sigma^2_{2}}{n_{2}}\longrightarrow \text{SE}(\bar{X}_{1}-\bar{X}_{2})=\sqrt{ \frac{\sigma^2_{1}}{n_{1}}+\frac{\sigma^2_{2}}{n_{2}} }$$
Since we typically don't know the population variance $\sigma^2$, replace it with the sample variance $s^2$
$$\longrightarrow \text{SE}(\bar{X}_{1}-\bar{X}_{2})=\sqrt{ \frac{s^2_{1}}{n_{1}}+\frac{s^2_{2}}{n_{2}} }$$
Then, the confidence interval for $\mu_{1}-\mu_{2}$ is
$$
(\bar{X}_{1}-\bar{X}_{2}) \pm z_{\frac{\alpha}{2}}\sqrt{ \frac{s^2_1}{n_{1}} + \frac{s^2_{2}}{n_{2}} }
$$
## CI for Difference in Proportions
- Group 1 has unknown population proportion $p_{1}$
- Group 2 has unknown population proportion $p_{2}$
- Build a confidence interval to estimate $p_{1}-p_{2}$

Estimate $p_{1}-p_{2}$ with $\hat{p}_{1}-\hat{p}_{2}$
$$\mathbb E(\hat{p}_{1}-\hat{p}_{2})=p_{1}-p_{2}$$
$$\text{Var}(\hat{p}_{1}-\hat{p}_{2})=\frac{p_{1}(1-p_{1})}{n_{1}}+\frac{p_{2}(1-p_{2})}{n_{2}}\longrightarrow \text{SE}(\hat{p}_{1}-\hat{p}_{2})=\sqrt{ \frac{p_{1}(1-p_{1})}{n_{1}}+\frac{p_{2}(1-p_{2})}{n_{2}} }$$
Since we don't know the population proportion $p$, replace it with sample proportion $\hat{p}$
$$\longrightarrow \text{SE}(\hat{p}_{1}-\hat{p}_{2})=\sqrt{ \frac{\hat{p}_{1}(1-\hat{p}_{1})}{n_{1}}+\frac{\hat{p}_{2}(1-\hat{p}_{2})}{n_{2}} }$$
Then, the confidence interval for $p_{1}-p_{2}$ is
$$
(\hat{p}_{1}-\hat{p}_{2}) \pm z_{\frac{\alpha}{2}} \sqrt{ \frac{\hat{p}_{1}(1-\hat{p}_{1})}{n_{1}}+\frac{\hat{p}_{2}(1-\hat{p}_{2})}{n_{2}} }
$$
## Examples
_Example_: Taxable Income
We obtain IRS records from east coast and west coast for the year 2000. For 1000 records obtained from the east coast, the mean taxable income is $37,200 and standard deviation is $10,100. For 2000 records obtained from the west coast, the mean taxable income is $42,000 and standard deviation is $15,600. Construct a 95% confidence interval to compare the mean taxable income between the two regions.

| East                | West                |
| ------------------- | ------------------- |
| $n_{1}=1000$        | $n_{2}=2000$        |
| $\bar{x}_{1}=37200$ | $\bar{x}_{2}=42000$ |
| $s_{1}=10100$       | $s_{2}=15600$       |
$$
\begin{align}
(\bar{x}_{1}-\bar{x}_{2}) &\pm z_{0.025}\sqrt{ \frac{s_{1}^2}{n_{1}}+\frac{s_{2}^2}{n_{2}} } \\
-4800 &\pm 927 \\
(-5,727 &, -3,873)
\end{align}
$$
- We are 95% confident that the different in population mean taxable incomes between east coast and west coast is between -$5727 and -$3873
OR
- We are 95% confident that the true mean taxable income in the east coast is less than that of the west coast by between $3873 and $5727

_Example_: Digital Communications
Suppose we are interested in comparing the corruption rates of messages sent using 2 different digital communication systems. Out of a 100 messages sent by system A, 5 are corrupted in transmission. Out of a 100 messages sent by system B, 10 are corrupted in transmission. What's the different in the corruption rates? Calculate a 98% confidence interval to estimate the different in the corruption rates.

| A                 | B                |
| ----------------- | ---------------- |
| $n_{1}=100$       | $n_{2}=100$      |
| $\hat{p}_{1}=.05$ | $\hat{p}_{2}=.1$ |
$$
\begin{align} \\
z_{.01}&=2.33\\
(\hat{p}_{1} - \hat{p}_{2}) &\pm z_{.01}\sqrt{ \frac{{\hat{p}_{1}(1-\hat{p}_{1})}}{n_{1}} + \frac{{\hat{p}_{2}(1-\hat{p}_{2})}}{n_{2}} } \\
-0.05 &\pm 0.086 \\
(-0.136&, 0.036)
\end{align}
$$
- We are 98% confident that the difference in true corruption rates between system A and B (A - B) is between -0.136 and 0.036
OR
- We are 98% confident that the population corruption rate of system A is between 0.136 less than and 0.036 greater than the population corruption rate of system B.
_Note_: Since 0 is contained in the confidence interval, there is no significant evidence of difference between system A and B.