---
tags:
  - Notes
  - STAT330
---
# Joint Distribution (two discrete random variables)
## Joint PMF
Often, real problems deal with more than 1 variable and it's not sufficient to model the variables separately. Thus, we need to consider their _joint_ behavior.

For two discrete variables $X$ and $Y$, the __joint probability mass function (pmf)__ is defined as:
$$p_{X,Y}(x,y)=\mathbb P(\{X=x\}\cap\{Y=y\})=\mathbb P(X=x, Y=y)$$

_Example_: A box contains 5 unmarked processors of different speeds:

| speed (MHz) | 400 | 450 | 500 |
| ----------- | --- | --- | --- |
| count       | 2   | 1   | 2   |
$X=$ speed of the first selected processor
$Y=$ speed of the second selected processor
E.g. picking a 500 MHz, then 400 MHz processors is $\mathbb P(500, 400)=\frac{2}{5}\cdot\frac{2}{4}=0.2$

The (joint) _probability table_ below gives the probabilities for each processor combination

|                |     |         | 2nd proc ($Y$) |       |
| -------------- | --- | ------- | -------------- | ----- |
|                | mHz | 400     | 450            | 500   |
|                | 400 | _0.1_   | 0.1            | 0.2   |
| 1st proc ($X$) | 450 | __0.1__ | _0.0_          | 0.1   |
|                | 500 | __0.2__ | __0.1__        | _0.1_ |
1. What is the _probability_ that $X=Y$?
$$
\begin{align}
\mathbb P(X=Y)&= \\
&=p_{X,Y}(400, 400)+p_{X,Y}(450,450)+p_{X,Y}(500,500) \\
&= 0.1+0+0.1 \\
&= 0.2
\end{align}
$$
2. What is the __probability__ that $X>Y$?
$$
\begin{align}
\mathbb P(X>Y) &= \\
&=p_{X,Y}(450,400)+p_{X,Y}(500,400)+p_{X,Y}(500,450) \\
&= 0.1+0.2+0.1 \\
&=0.4
\end{align}
$$
## Marginal PMF
We obtain the __marginal pmf__ from the margins of the joint probability table. This is obtained by summing up the cells row-wise or column-wise.

The __marginal probability mass functions__ $p_{X}(x)$ and $p_{Y}(y)$ can be obtained from the joint pmf $p_{X,Y}(x,y)$ by
$$
\begin{align}
p_{X}(x)&=\sum_{y}^{}p_{X,Y}(x,y) \\
p_{Y}(y)&=\sum_{x}^{}p_{X,Y}(x,y)
\end{align}
$$
For $p_X(x)$ you keep the $x$ constant. For $p_{Y}(y)$, you keep the $y$ constant. You're just adding up the row ($x$) or column $y$.

|                |            |         | 2nd proc ($Y$) |         |            |
| -------------- | ---------- | ------- | -------------- | ------- | ---------- |
|                | MHz        | 400     | 450            | 500     | $p_{X}(x)$ |
|                | 400        | 0.1     | 0.1            | 0.2     | _0.4_      |
| 1st proc ($X$) | 450        | 0.1     | 0.0            | 0.1     | _0.2_      |
|                | 500        | 0.2     | 0.1            | 0.1     | _0.4_      |
|                | $p_{Y}(y)$ | __0.4__ | __0.2__        | __0.4__ | 1          |
Thus, the marginal pmf are
X:

| $x$      | 400 | 450 | 500 |
| -------- | --- | --- | --- |
| $p_X(x)$ | 0.4 | 0.2 | 0.4 |
Y:

| $y$      | 400 | 450 | 500 |
| -------- | --- | --- | --- |
| $p_Y(y)$ | 0.4 | 0.2 | 0.4 |
## Expectation
The __expected value__ of a function of several variables is
$$\mathbb E[h(X,Y)]=\sum_{x,y}^{}h(x,y)p_{X,Y}(x,y)$$
Note that $\sum_{x,y}=\sum_{x}\sum_{y}^{}$. This seems complicated, but can be simplified to get $\mathbb E(X)$ and $\mathbb E(Y)$, giving us
$$
\begin{align}
\mathbb E(X)&=\sum_{x}xp_{X}(x) \\
\mathbb E(Y)&=\sum_{x}yp_{Y}(y)
\end{align}
$$
Wait, we already knew this!
This is used for calculating covariance, although we need $\mathbb E(XY)$. Take $h(X,Y)=X\cdot Y$ and plug that in to get
$$\mathbb E(XY)=\sum_{x,y}^{}xyp_{X,Y}(x,y)$$
## Covariance
For two variables, we can measure how "similar" their values are using covariance and correlation.

The __covariance__ of 2 random variables $X,Y$ is given by
$$\text{Cov}(X,Y)=\mathbb E[(X-\mathbb E(X))(Y-\mathbb E(Y))]$$
This definition is similar to $\text{Var}(X)$. In fact, $Cov(X,Y)=\text{Var}(X)$. In practice, this shortcut can be used to obtain covariance:
$$\text{Cov}(X,Y)=\mathbb E(XY)-\mathbb E(X)\mathbb E(Y)$$
## Correlation
The __correlation__ between 2 random variables $X,Y$ is given by
$$\rho=Corr(X,Y)=\frac{\text{Cov}(X,Y)}{\sqrt{ \text{Var}(X)\cdot \text{Var(Y)}}}$$

Properties of Correlation ($\rho$):
- $\rho$ is a measure of linear association between $X$ and $Y$
- $-1\leq \rho\leq 1$
- $\rho$ near $\pm 1$ indicates a strong linear relationship
- $\rho$ near $0$ indicates a lack of linear association

Back to the _Example_ above:

|                |     |     | 2nd proc ($Y$) |     |
| -------------- | --- | --- | -------------- | --- |
|                | MHz | 400 | 450            | 500 |
|                | 400 | 0.1 | 0.1            | 0.2 |
| 1st proc ($X$) | 450 | 0.1 | 0.0            | 0.1 |
|                | 500 | 0.2 | 0.1            | 0.1 |
3. What is the correlation between $X$ and $Y$
$\mathbb E(X)=\mathbb E(Y)=450$
$\text{Var(X)}=\text{Var}(Y)=2000$
$\text{Cov}(X,Y)=\mathbb E(XY)-\mathbb E(X)\mathbb E(Y)$
$$
\begin{align}
\text{Cov}(X,Y)=\mathbb E(XY)-\mathbb E(X)\mathbb E(Y)\\
\mathbb E(XY)&=\sum_{X,Y}^{}xyp_{X,Y}(x,y) \\
&= (400)(400)(0.1)+(400)(450)(0.1)+(400)(500)(0.2)+\dots+(500)(500)(0.1) \\
&=202,000 \\
\text{Cov}(X,Y)=202000-(450)(450)=-500
\end{align}
$$
$$Corr(X,Y)=\frac{\text{Cov(X,Y)}}{\sqrt{ \text{Var}(X)\cdot \text{Var}(Y) }}=\frac{500}{\sqrt{ 2000^2 }}=-0.25$$
This indicates a weak relationship between $X$ and $Y$.
## Independence of two discrete random variables
RVs are independent if all events of the form $\{ X=x \}$ and $\{ Y=y \}$ are independent ($\mathbb P(A\cap B)=\mathbb P(A)\mathbb P(B)$).
For independence, we need
$$p_{X,Y}(x,y)=p_{X}(x)p_{Y}(y)\quad \text{for all} \ x,y$$
- Check if this holds for all possible combos of $x$ and $y$
- If we find one contradiction, then we do not have independence

_SHORT CUT_: If two random variables are independent, then they have $\text{Cov}(X,Y)=0$.
Note: The converse is not always true
- All independent random variables have 0 covariance
- Some dependent random variables also have 0 covariance

Again back to our _Example_:
4. Are $X$ and $Y$ independent?
- Check whether $p_{X,Y}(x,y)=p_{X}(x)p_{Y}(y) \quad \text{for} \ x,y \ \text{pairs}$
	- $p_{X,Y}(450,450)=0\neq (0.2)(0.2)=p_{X}(450)p_{Y}(450)$
	- $X$ and $Y$ are NOT independent!
- Alternatively,
	- $\text{Cov}(X,Y)=-500\neq 0$
	- $X$ and $Y$ are NOT independent!
## More on Expectation and Variance
Let $X$ and $Y$ be random variables, and $a,b,c$ be real numbers.
$$
\text{Var}(aX+bY+c)=a^2\text{Var}(X)+b^2\text{Var}(Y)+2ab\text{Cov}(X,Y)
$$
Recall that for independent variables, $\text{Cov}(X,Y)=0$. Thus, if $X$ and $Y$ are independent, this simplifies to
$$\text{Var}(aX+bY+c)=a^2\text{Var}(X)+b^2\text{Var}(Y)$$


Let $X$ and $Y$ be random variables
If $X$ and $Y$ are independent, this simplifies to
$$
\begin{align}
\mathbb E(XY)&=\sum_{x,y}^{}xyp_{X}(x)p_{Y}(y) \\
&= \sum_{x}^{}xp_{X}(x)\sum_{y}^{}yp_{Y}(y) \\
&=\mathbb E(X)\mathbb E(Y)
\end{align}
$$
If $X$ and $Y$ are independent, $\mathbb E(XY)=\mathbb E(X)\mathbb E(Y)$
