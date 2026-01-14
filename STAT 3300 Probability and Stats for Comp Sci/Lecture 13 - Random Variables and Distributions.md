---
tags:
  - Notes
  - STAT330
---
# Random Variables & Distributions
## Random Variable
- Random variables (RV) connect a random experiment to data
- Denote random variables with capital letters ($X, Y, Z$)
- The values of a RV are determined by the outcome of a random experiment

A __random variable (RV)__ is a function that maps the sample space ($\Omega$) to real numbers $\mathbb R$.  It is the outcome of a random experiment.
![[rv_definition.png|500]]

_Example_: Suppose you toss 3 coins, and observe the face up for each flip. $\Omega=\{ HHH, HHT,..,TTT \}, \quad |\Omega|=8$
We are interested in the number of heads we obtain in 3 coin tosses.
What is the random variable $X$? It's the number of heads in 3 coin tosses.
_Notation_:
$X=$ random variable
$x=$ realized value
$X=x \Rightarrow$ "random variable $X$ takes on the value $x$"
$\{ X=x \}$ is just an event
Consider the event 1 or 2 heads. This is $\{ X=1 \}\cup \{ X=2 \}$
### Types of Random Variables
There are two types of random variables:
- __Discrete Random Variable__: Sample space ($\Omega$) maps to finite or countably infinite set in $\mathbb R$
	- Ex: $\{ 1,2,3 \},\ \{ 1,2,3,4,\dots \}$
- __Continuous Random Variable__: Sample space ($\Omega$) maps to an uncountable set in $\mathbb R$
	- Ex: $(0, \infty),\ (10,20)$

The __image__ of a random variable is defined as the values the random variable can take on.
$$
\mathrm{Im}(X)=\{ x: x=X(\omega) \ \text{for some} \ \omega \in \Omega \}
$$

_Example_: 
1. Put a disk drive into service. Let $Y=$ time till the first major failure. $\mathrm{Im}(Y)=(0, \infty)$
	1. Image of $Y$ is an interval (uncountable) $\rightarrow Y$ is a continuous random variable.
2. Flip a coin 3 times. Let $X=$ number of heads obtained. $\mathrm{Im}(X)=\{ 0,1,2,3 \}$.
	1. Image of $X$ is a finite set $\rightarrow X$ is a discrete random variable.
## Probability Mass Function
Two things to know about a random variable $X$:
1. What are the values $X$ can take on (its image)?
2. What is the probability that $X$ takes on each value?
1 and 2 together give the __probability distribution__ of $X$

Let $X$ be a discrete random variable.
The __probability mass function (pmf)__ of $X$ is
$$p_{X}(x)=\mathbb P(X=x)$$
Properties of pmf:
1. $0 \le p_{X}(x) \le 1$
2. $\sum_{x\in \mathrm{Im}(X)}^{}p_{X}(x)=1$

_Example_: Which of the following are valid probability mass functions (pmfs)?
1. 

| $x$        | -3  | -1   | 0    | 5    | 7    |
| ---------- | --- | ---- | ---- | ---- | ---- |
| $p_{X}(x)$ | 0.1 | 0.45 | 0.15 | 0.25 | 0.05 |
Valid
2. 

| $y$        | -1  | 0    | 1.5  | 3     | 4.5  |
| ---------- | --- | ---- | ---- | ----- | ---- |
| $p_{Y}(y)$ | 0.1 | 0.45 | 0.25 | -0.05 | 0.25 |
-0.05 breaks the first property, so NOT valid
3. 

| $z$        | 0    | 1    | 3    | 5    | 7    |
| ---------- | ---- | ---- | ---- | ---- | ---- |
| $p_{Z}(z)$ | 0.22 | 0.18 | 0.24 | 0.17 | 0.18 |
$0.22+0.18+0.24+0.17+0.18=0.99 \neq 1$ which breaks second property, NOT valid

---
_Example_: Suppose you toss 3 coins, and observe the face up for each flip. We are interested in the number of heads we obtain in 3 coin tosses.
1. Define the random variable $X$
$X=$ number of heads in 3 tosses
1. What is the image of $X$?
$\mathrm{Im}(X)=\{ 0,1,2,3 \}$
1. What is the pmf of $X$? (find $p_{X}(x)$ for all $x$)
$\mathbb P(X=0)=\left( \frac{1}{2} \right)^3=\frac{1}{8}$
$\mathbb P(X=1)= \mathbb P(\{ HTT \}\cup \{ THT \}\cup \{ TTH \})= \frac{1}{8}+\frac{1}{8}+\frac{1}{8}=\frac{3}{8}$
$\mathbb P(X=2)=\mathbb P(\{ HHH \}\cup \{ HTH \}\cup \{ THH \})=\frac{1}{8}+\frac{1}{8}+\frac{1}{8}=\frac{3}{8}$
$\mathbb P(X=3)=\mathbb P(HHH)=\frac{1}{8}$

| $x$        | 0   | 1   | 2   | 3   |
| ---------- | --- | --- | --- | --- |
| $p_{X}(x)$ | 1/8 | 3/8 | 3/8 | 1/8 |
$\mathbb P(X \le 1)=\mathbb P(X=0)+\mathbb P(X=1)=\frac{1}{8}+\frac{3}{8}=\frac{1}{2}$
$\mathbb P(X\gt 1)=1-\mathbb P(X \le 1)=1-\frac{1}{2}=\frac{1}{2}$
## Cumulative Distribution Function
The __cumulative distribution function (cdf)__ of $X$ is
$$F_{X}(t)=\mathbb P(X \le t)$$
- The pmf is $p_{X}(x)=\mathbb P(X=x)$, the probability that RV $X$ is equal to the value $x$
- The cdf is $F_{X}(t)=\mathbb P(X \le t)$, the probability that RV $X$ is less than or equal to $t$

The relationship between the two is
$$
F_{X}(t)=\mathbb P(X\le t)=\sum_{x\le t}^{}p_{X}(x)=\sum_{x \le t}^{}\mathbb P(X=x)
$$
Properties of cdf:
1.  $0 \le F_{X}(t) \le 1$
2. $F_{X}$ is non-decreasing (if $a \le b$, then $F(a) \le F(b)$)
3. $\lim_{ t \to -\infty }F_{X}(t)=0$ and $\lim_{ t \to \infty }F_{X}(t)=1$
4. $F_{X}$ is right-continuous with respect to $t$


_Example_: Roll a fair die. Let $X=$ number of dots on face up

| $x$        | 1   | 2   | 3   | 4   | 5   | 6   |
| ---------- | --- | --- | --- | --- | --- | --- |
| $p_{X}(x)$ | 1/6 | 1/6 | 1/6 | 1/6 | 1/6 | 1/6 |
| $F_{X}(x)$ | 1/6 | 2/6 | 3/6 | 4/6 | 5/6 | 1   |
![[cdf die roll.png|500]]
$F_{X}(t)=\mathbb P(X \le t)$
$F_{X}(1)=\mathbb P(X\le 1)$
$F_{X}(2)=\mathbb P(X\le 2)=\mathbb P(X=2)+\mathbb P(X=1)$

$F_{X}(0.5)=0$
$F_{X}(2.5)=\mathbb P(X \le 2.5)=\frac{2}{6}$

$F_{X}(20)=1$

---
_Example_: Suppose you toss 3 coins and observe the face up for each flip. We are interested in the number of heads we obtain in 3 coin tosses. (Same as coin example for pmf)

| $x$        | 0   | 1   | 2   | 3   |
| ---------- | --- | --- | --- | --- |
| $p_{X}(x)$ | 1/8 | 3/8 | 3/8 | 1/8 |
| $F_{X}(x)$ | 1/8 | 4/8 | 7/8 | 1   |
What is the cdf of $X$?
$\mathbb P(X\le 1)=F_{X}(1)=\frac{4}{8}=\frac{1}{2}$