---
tags:
  - Notes
  - STAT330
---
# Reliability
## System Reliability
__Parallel__: A parallel system consists of $k$ components ($c_{1},\dots,c_{k}$) arranged such that the system works if and only if at least one of the $k$ components functions properly.

__Series__: A series system consists of $k$ components ($c_{1},\dots,c_{k}$) arranged such that system works if and only if ALL components function properly.

The __reliability__ of a system is the probability that the system works.

_Example_: Let $c_{1},\dots,c_{k}$ denote the $k$ components in a _parallel_ system. Assume the $k$ components operate independently, and $\mathbb P(c_{j} \text{ works})=p_{j}$, What is the reliability of the system?
$$
\begin{align}
\mathbb P(\text{system works})&=\mathbb P(\text{at least one component works}) \\
&= 1-\mathbb P(\text{all components fail}) \\
&=1-\mathbb P(c_{1} \text{ fails}\cap c_{2}\text{ fails}\cap\dots c_{k}\text{ fails}) \\
&= 1-\prod_{j-1}^{k}\mathbb P(c_{j}\text{ fails}) \\
&= 1-\prod_{j=1}^{k}(1-p_{j})
\end{align}
$$
___
_Example_: Let $c_{1},\dots,c_{k}$ denote the $k$ components in a _series_ system. Assume the $k$ components operate independently, and $\mathbb P(c_{j} \text{ works})=p_{j}$. What is the reliability of the system?
$$
\begin{align}
\mathbb P(\text{system works})&=\mathbb P(\text{all components works}) \\
&=\mathbb P(c_{1} \text{ works}\cap c_{2}\text{ works}\cap\dots c_{k}\text{ works}) \\
&= \prod_{j-1}^{k}\mathbb P(c_{j}\text{ works}) \\
&= \prod_{j=1}^{k}(p_{j})
\end{align}
$$
___
_Example_: Suppose a base is guarded by 3 radars ($R_1,R_2, R_3$) and the radars are independent of each other. The detection probability are
$\mathbb P(R_{1} \text{ detects})=0.95$
$\mathbb P(R_{2} \text{ detects})=0.98$
$\mathbb P(R_{3} \text{ detects})=0.99$
Does a system in _parallel_ or _series_ have higher reliability for this scenario?

Parallel
$$
\begin{align}
\mathbb P(\text{alarm}) &= \mathbb P(\text{at least one R detects}) \\
&= 1 - \mathbb P(\text{none detect}) \\
&= 1-[(.05)(0.02)(.01)]  \\
&=1-0.00001 \\
&=.99999
\end{align}
$$

Series
$$
\begin{align}
\mathbb P(\text{alarm}) &= \mathbb P(\text{all Rs detect}) \\
&=(.95)(.98)(.99) \\
&=.922
\end{align}
$$
Therefore, the parallel system is more reliable.

---
_Example_:
Given
   |--A--|--B--|
--|         |          |--
   |--B--|--D--|
P(A)=0.9
P(B)=0.8
P(C)=0.7
P(D)=0.6

What's the probability that the system works?
This is just a series with parallels. Thus,
$$
\begin{align}
\mathbb P(\text{system works}) &= \mathbb P(A \cap B\ \text{works}) \cap \mathbb P(B \cap D\ \text{works}) \\
\mathbb P(A\cap B\ \text{works})&= 1 - [(1-0.9)\cdot(1-0.8)]=.98 \\
\mathbb P(C \cap D\ \text{works})&= 1- [(1-0.7)(1-0.6)]=0.88 \\
\mathbb P(\text{system works}) &= .98 \cdot .88 \\
&= \boxed{.8624}
\end{align}
$$

