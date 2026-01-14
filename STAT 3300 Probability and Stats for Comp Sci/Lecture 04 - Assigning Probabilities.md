---
tags:
  - Notes
  - STAT330
---
# Assigning Probabilities
At this point, we know two ways to assign probabilities to events
1. When events are disjoint
	- Let A be a collection of k outcomes ($\omega_{1},\dots,\omega_{k}$) that are all _pairwise disjoint_
	- Use Kolmogorov's axiom 3: $\mathbb P(A)=\mathbb P(\cup_{i=1}^{k}\omega_{i})=\sum_{i=1}^{k}\mathbb P(\omega_{i})$
_Example_: Roll a die. Suppose event A is rolling an even number. (Assume all numbers are equally like $\rightarrow \mathbb P(\omega)=\frac{1}{6}$ for all $\omega$). 
$\Omega=\{ 1,2,3,4,5,6 \}$
$A=\{ 2,4,6 \}$
$$
\begin{aligned}
\mathbb P(A) &= \mathbb P(\text{"2" or "4" or "6"})\\
&= \mathbb P(\text{"2"} \cup \text{"4"} \cup \text{"6"})\\
&= \mathbb P(2) + \mathbb P(4) + \mathbb P(6)\\
&= \frac{3}{6} = \frac{1}{2}
\end{aligned}
$$


2. When events may or may not be disjoint
	- Start with known probability of some of the events
	- Use this information and Kolmogorov's axioms to deduce probabilities of other events
	- Drawing Venn diagrams will simplify the problem
_Example_: Suppose in a small college of 1000 students, 650 students own iPhones, 400 students own MacBooks, and 300 students own both.
Defines events: I = owns iPhone and M = owns MacBook
<u>Known</u>
$\mathbb P(I)=0.65$
$\mathbb P(M)=0.40$
$\mathbb P(I \cap M)=0.30$
a. What is the probability of owning an iPhone OR a MacBook?
$$
\begin{aligned}
\mathbb P(I\cup M) &= \mathbb P(I) + \mathbb P(M) - \mathbb P(I\cap M)\\
&= 0.65+0.4-0.3\\
&= 0.75
\end{aligned}
$$
b. What is the probability of owning neither an iPhone nor a MacBook?
$$
\begin{aligned}
\mathbb P(\bar{I}\cap \bar{M}) &= \mathbb P(\overline{I\cup M})\\
&= 1-\mathbb P(I\cup M)\\
&=1-0.75\\
&=0.25
\end{aligned}
$$
	Using DeMorgan's law
c. What is the probability of owning only an iPhone (i.e. owning an iPhone and no MacBook)?
$$
\begin{aligned}
&\mathbb P(I\cap\bar{M})\\
I &= (I\cap \bar{M}) \cup (I\cap M)\\\\
\mathbb P(I) &= \mathbb P(I\cap \bar{M}) + \mathbb P(I\cap M)\\\\
\mathbb P(I \cap \bar{M}) &= 0.65-0.3\\
&= 0.35
\end{aligned}
$$
	Kolmogorov's third axiom
d. What is the probability of not owning an iPhone?
$$
\begin{aligned}
\mathbb P(\bar{I}) &= 1 - \mathbb P(I)\\
&= 1 - 0.65\\
&= 0.35
\end{aligned}
$$