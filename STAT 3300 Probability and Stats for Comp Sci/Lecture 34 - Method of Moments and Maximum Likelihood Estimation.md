---
tags:
  - Notes
  - STAT330
---
# Method of Moments & Maximum Likelihood Estimation
Our first attempt at finding estimators got us
$$
\begin{align}
\mu=\mathbb E(X)&\rightarrow \hat{\mu}=\frac{1}{n}\sum_{}^{}X_{i}=\bar{X} \\
\sigma^2=\text{Var}(X)&\rightarrow \hat{\sigma}^2=\frac{1}{n-1}\sum_{}^{}(X_{i}-\bar{X})^2=S^2
\end{align}
$$
## Method of Moments (MoM)
- The __kth moment__ of a RV is defined as $\mu_{k}=\mathbb E(X^k)$
- The __kth sample moment__ is defined as $m_{k}=\frac{1}{n}\sum_{i=1}^{n}X_{i}^k$
The __method of moments (MoM)__ estimators for parameters are found by equating (known) sample moments to (unknown) population moments, and then solving for the parameters in terms of the data.
- If our model has more than one unknown parameter, we need to make equations with more than one moment.
- In general, we need $k$ equations to derive MoM estimators for $k$ parameters.

To obtain MoM estimators for $k$ parameters: Set the sample moments ($m_{k}$) equal to population moments ($\mu_{k}$) and solve.
$$
\begin{align}
m_{1}=\mu_{1}&\rightarrow \frac{1}{n}\sum x_{i}\rightarrow \mathbb E(X)  \\
m_{2}=\mu_{2}&\rightarrow \frac{1}{n}\sum x_{i}^2\rightarrow \mathbb E(X^2)  \\
&\vdots \\
m_{k}=\mu_{k}&\rightarrow \frac{1}{n}\sum x_{i}^k\rightarrow \mathbb E(X^k)
\end{align}
$$
Note:
- MoM estimators may be biased
- Sometimes you can get estimates outside of parameter space
### Examples
_Example_: Let $X_{1},\dots,X_{n}\stackrel{iid}{\sim}\text{Geo}(p)$. Estimate one parameter $p$—need the first moment
- 1st (population) moment: $\mu_{1}=\mathbb E(X)=\frac{1}{p}$
- 1st sample moment is $m_{1}=\frac{1}{n}\sum_{i=1}^{n}X_{i}=\bar{X}$
Set 1st moment equal to 1st sample moment and solve for $p$.
$$\frac{1}{p}=\bar{X}\rightarrow \hat{p}_{MoM}=\frac{1}{\bar{X}}$$
---
_Example_: Let $X_{1},\dots,X_{n}\stackrel{iid}{\sim}N(\mu,\sigma^2)$ Estimate two parameters $\rightarrow$ need first two moments.
Set the first two moments equal to the first two sample moments.
1. $\frac{1}{n}\sum_{i=1}^{n} X_{i}=\mathbb E(X)$
2. $\frac{1}{n}\sum_{i=1}^{n} X_{i}^2=\mathbb E(X^2)$
For our random variables, $\mathbb E(X)=\mu$ and $\text{Var}(X)=\sigma^2$
From Eq 1, we have $\frac{1}{n}\sum_{}^{}X_{i}=\mathbb E(X)=\mu$
$\rightarrow\hat{\mu}_{MoM}=\frac{1}{n}\sum_{}^{}X_{i}$
$\rightarrow\hat{\mu}_{MoM}=\bar{X}$
$\text{Var}(X)=\mathbb E(X^2)-\mathbb E(X)^2\rightarrow \mathbb E(X^2)=\text{Var}(X)+\mathbb E(X)^2=\sigma^2+\mu^2$
From Eq 2, we have
$$
\begin{align}
\frac{1}{n}\sum_{i=1}^{n}X_{i}^2 &= \mathbb E(X^2)=\sigma^2+\mu^2 \\
\rightarrow \sigma^2 &= \frac{1}{n}\sum_{i=1}^{n}X_{i}^2-\mu^2 \\
\rightarrow \hat{\sigma}^2_{MoM} &= \frac{1}{n}\sum_{i=1}^{n}X_{i}^2-\hat{\mu}^2_{MoM} \\
&= \frac{1}{n}\sum_{i=1}^{n}X_{i}^2-\bar{X}^2 \\
&=\frac{1}{n}\sum_{i=1}^{n}(X_{i}-\bar{X})^2
\end{align}
$$
This is a biased version of our previously found $\hat{\sigma}^2$ ($\frac{1}{n}$ vs $\frac{1}{n-1}$)
## Maximum Likelihood Estimation (MLE)
We have $X_{1},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$, where $f_{X}(x)$ has (unknown) parameter $\theta$.
The model for our data is the __joint distribution__ of $X_{1},\dots,X_{n}$
$$f_{X}(x_{1},\dots,x_{n})=\prod_{i=1}^{n}f_{X}(x_{i})$$
When the joint distribution is viewed as a function of the unknown parameter, it is referred to as the __likelihood function__
$$\mathcal{L}(\theta)=\prod_{i=1}^{n}f_{X}(x_{i})$$
---
_Example_: $X_{i},\dots,X_{n}\stackrel{iid}{\sim}Pois(\lambda)$
The marginal distribution of each $X_{i}$ is
$$f_{X}(x)=\frac{e^{-\lambda}\lambda^{x_{i}}}{x_{i}!}$$
The joint distribution/likelihood function is
$$
\begin{align}
\mathcal L(\lambda)=f(x_{1},\dots,x_{n}) &= \prod_{i=1}^{n}f_{X}(x_{i}) \\
&= \prod_{i=1}^{n} \frac{e^{-\lambda}\lambda^{x_{i}}}{x_{i}!} \\
&= \frac{e^{-n\lambda}\lambda^{\sum_{i=1}^{n}x_{i}}}{\prod_{i=1}^{n}x_{i}!}
\end{align}
$$
---
A __maximum likelihood estimator__ $\hat{\theta}_{\text{MLE}}$ of $\theta$ is the function that "maximizes the likelihood (probability) of the data"
Thus, the MLE maximizes the joint distribution model or likelihood function:
$$\hat{\theta}_{\text{MLE}}=\operatorname*{argmax}_{\theta \in \Theta}\mathcal{L}(\theta)=\operatorname*{argmax}_{\theta\in \Theta}\prod_{i=1}^{n}f(x_{i})$$
---
_Example_: Flip a coin 10 times. Let $X$ be the number of heads obtained. A reasonable model for $X$ is $\text{Bin}(n=10,p)$ where $p$ is our unknown parameter that we would like to estimate.
Suppose we observe the value $x=3$. (only 1 data value)
Since there's only one data value, the likelihood/joint distribution is just the marginal distribution $f(x)$:
$$
\begin{align}
\mathcal{L}(p)=f(x)&=\binom{10}{x}p^x(1-p)^{10-x} \\
&= \binom{10}{3}p^x(1-p)^{10-3} \\
&= 120p^3(1-p)^7
\end{align}
$$
What value of $p$ maximizes the likelihood?
$$
\begin{align}
p=0.2 &\Rightarrow \mathcal{L}(.2)=0.201 \\
p=0.9 &\Rightarrow \mathcal{L}(.2)=.00000875 \\
\Aboxed{ p=0.3 &\Rightarrow \mathcal{L}(.2)=0.267}\\
p=0.4 &\Rightarrow \mathcal{L}(.2)=0.215 \\
\end{align}
$$
![[mlemax.png]]

- Maximizing the likelihood from $\mathcal L(\theta)$ when there are multiple observed values becomes difficult.
- The common trick is to use the __log-likelihood function__ instead:
$$\ell(\theta)=\log\mathcal{L}(\theta)$$
	where $\ell(\cdot)$ is the natural log. Since $\ell(\cdot)$ is increasing, the same $\theta$ that maximizes log-likelihood $\ell(cdot)$ also maximizes the likelihood $\mathcal L(\theta)$.
- Use calculus to find the maximum of $\ell(\theta)$

To find MLE
1. Find the likelihood function $\mathcal L(\theta)=\prod_{i=1}^n f(x_{i})$
2. Find the log-likelihood function $\ell(\theta)=\log\mathcal L(\theta)$
3. Take the first derivative $\ell'  (\theta)=\frac{d}{d\theta}\ell(\theta)$
4. Set $\ell'(\theta)=0$ and solve for $\theta$, this is your $\hat{\theta}_{\text{MLE}}$
5. Check if the second derivative $\ell''(\theta)<0$ to make sure $\hat{\theta}_{\text{MLE}}$ is maximum
### MLE Examples
_Example_: Roll a 6d die until you get a 6 and record the number of rolls. Repeat for 100 trials. For $i=1,\dots,100$
$$
\begin{align}
X_{i} = \text{\# of rolls until you obtain a 6 in the }i^{th} \text{ trial}\\
X_{i}\stackrel{iid}{\sim}\text{Geo}(p) \ \text{and}\ f(x_{i})=p(1-p)^{x_{i}-1}
\end{align}
$$
Data:

| x   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #   | 18  | 20  | 8   | 9   | 9   | 5   | 8   | 3   | 5   |
| x   | 11  | 14  | 15  | 16  | 17  | 20  | 21  | 27  | 29  |
| #   | 3   | 3   | 3   | 1   | 1   | 1   | 1   | 1   | 1   |
1. Find the likelihood function $\mathcal L(p)$
$$\mathcal L(p)=\prod_{i=1}^{n}f(x_{i})=\prod_{i=1}^{n}p(1-p)^{x_{i}-1}=p^n(1-p)^{\sum_{i=1}^{n}x_{i}-n}$$
2. Find the log-likelihood function $\ell(p)=\log\mathcal L(p)$
$$\ell(p)=\log\mathcal L(p)=n\log(p)+\left(\sum_{i=1}^{n}x_{i}-n\right)\log(1-p)$$
3. Take the 1st derivative with respect to $p$: $\ell'(p)$
$$
\begin{align}
\ell'(p)=\frac{d}{dp}\ell(p)&=\frac{d}{dp}\left[ n\log(p)+\left( \sum_{i=1}^{n}x_{i}-n \right)\log(1-p) \right] \\
&= \frac{n}{p}-\frac{\sum_{i=1}^{n}x_{i}-n}{1-p}
\end{align}
$$
4. Set $\ell'(p)=0$ and solve for $p$
$$
\begin{align} \\
\frac{d}{dp}\ell(p)&=0 \\
\frac{n}{p} &= \frac{\sum_{i=1}^{n}x_{i}-n}{1-p} \\
\frac{{1-p}}{p} &= \frac{\sum_{i=1}^{n}x_{i}-n}{n} \\
\frac{1}{p}-1 &= \frac{\sum_{}^{}x_{i}}{n}-1 \\ \\
\Rightarrow \hat{p}_{\text{MLE}} &= \frac{n}{\sum_{}^{}x_{i}} \\
\hat{p}_{\text{MLE}} &= \frac{1}{\bar{X}}
\end{align}
$$
5. 2nd derivative test to confirm we have maximum
$$
\begin{align}
\frac{d^2}{dp^2}\ell(p) &= -\frac{n}{p^2}-\frac{\sum_{}^{}x_{i}-n}{(1-p)^2} < 0 \\
\hat{p}_{\text{MLE}} &= \frac{1}{\bar{X}}
\end{align}
$$
6. Plug in the data into our MLE
$$
\begin{align}
n &= 100 \\
\sum_{}^{}x_{i} &= 568 \\
\bar{x} &= 5.68 \\
\hat{p}_{\text{MLE}} &= \frac{1}{5.68}=0.176
\end{align}
$$
