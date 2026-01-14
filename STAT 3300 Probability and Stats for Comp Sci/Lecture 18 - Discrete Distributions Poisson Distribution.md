---
tags:
  - Notes
  - STAT330
---
# Discrete Distributions: Poisson Distribution
## Poisson Distribution
The __Poisson Distribution__ is used to model the number of ("rare") events occurring in a fixed interval of time.

Examples of Poisson RVs:
- $Y=\text{number of meteorites that strike Earch in a year}$
- $Z=\text{number of patients arriving to emergency rooms from 10-11 pm}$

Then $X=$ number of events occurring during an interval. This random variable $X$ follows a __Poisson Distribution__
$$X\sim Pois(\lambda)$$
where $\lambda>0$ is called the rate parameter (avg. rate of occurrence)
You can also view $\lambda$ as $p=\frac{\lambda}{n}\quad \text{thus}\quad np=\lambda$
Thus,
$$X\sim Bin(100,\frac{1}{36})\approx Y\sim Pois(\frac{100}{36})$$
This is a rough approximation

This gives us a _probability mass function_ of
$$p_{X}(x)=\frac{e^{-\lambda}\lambda^x}{x!} \ \text{for} \ x=0,1,2,3,\dots$$
where $\lambda>0$ is the rate parameter

The _cumulative distribution function_ is
$$F_{X}(t)=\mathbb P(X\leq t)=\sum_{x=0}^{\lfloor t \rfloor }p_{X}(x)$$
This then has the _expected value_: $\mathbb E(X)=\lambda$
And the _variance_: $\text{Var}(X)=\lambda$
## Poisson Distribution Examples
_Example_: Suppose the number of customers entering the West Street Deli can be modeled using a Poisson Distribution. Customers enter the deli at an average rate of 10 customers every 10 minutes ($\lambda$) during the lunch rush.
Between 12pm and 12:10pm today, what is the probability that
1. exactly 3 customers enter?
2. at most 3 customers enter?
3. at least 4 customers enter?
4. Between 8 and 10 customers enter? (inclusive)
5. What is the expected value of the random variable?
6. What is the variance of the random variable?
7. What is the probability that at most 25 customers enter between 12 and 12:30?

Define the RV: $X=\text{number of customers who arrive between 12 and 12:10}$
Distribution: $X\sim Pois(10)$
This gives us $p_{X}(x)=\frac{e^{-10}10^x}{x!}$
1. What is the probability that exactly 3 customers enter?
$$\mathbb P(X=3)=\frac{e^{-10}10^3}{3!}=0.008$$
2. What is the probability that at most 3 customers enter?
$$
\begin{align}
\mathbb P(X\leq 3)&=\mathbb P(X=0)+\dots+\mathbb P(X=3) \\
&= F_{X}(3) \\
&= 0.01
\end{align}
$$
3. What is the probability that at least 4 customers enter?
$$
\begin{align}
\mathbb P(X\geq 4)&=1-\mathbb P(X<3)=1- \mathbb P(X\leq 3) \\
&= 1 - 0.01 \\
&=0.99
\end{align}
$$
4. What is the probability that between 8 and 10 customers enter ?(inclusive)
$$
\begin{align}
\mathbb P(8\leq X\leq10) &= \mathbb P(X=8)+\mathbb P(X=9)+\mathbb P(X=10) \\
&= F_{X}(10)-F_{X}(7) \\
&= 0.363
\end{align}
$$
5. What is the expected value of the random variable?
$$\mathbb E(X)=\lambda=10$$
6. What is the variance of the random variable?
$$\text{Var}(X)=\lambda=10$$
7. What is the probability that at most 25 customers enter between 12 and 12:30?
$$
\begin{align}
X&=\text{number of customers between 12 and 12:30} \\
X&\sim Pois(30) \\
\text{then,} \\
p_{X}(x)&=\frac{e^{-30}30^x}{x!}\\
\mathbb P(X\leq 25) &= \sum_{i=1}^{25}p_{X}(x)\\
&=0.208
\end{align}
$$