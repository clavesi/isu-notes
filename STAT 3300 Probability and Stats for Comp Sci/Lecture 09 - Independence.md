---
tags:
  - Notes
  - STAT330
---
# Independence
Using the [[Lecture 08 - Conditional Probability#^787b06|example]] (iPhones and MacBook) from last lecture, we saw that knowing an event occurred changed the probability of another event occurring.

However, sometimes knowing an event doesn't change the probability of the other event. In this case, we say the events are _independent_.

Events A and B are __independent__ if and only if
1. $\mathbb P(A\cap B)=\mathbb P(A)\mathbb P(B)$
	or
2. $\mathbb P(A\vert B)=\mathbb P(A) \ \text{if} \ \mathbb P(B)\ne 0$

_Example_: Check if events are independent
Is owning an iPhone and owning MacBook independent?
Recall that $\mathbb P(I)=0.65,\ \mathbb P(M)=0.4,\ \mathbb P(I\cap M)=0.35$
$$
\begin{align}
\mathbb P(I\cap M)&=0.35\\
\mathbb P(I)\mathbb P(M)&=(0.65)(0.4) \ne 0.35 = \mathbb P(I\cap M) \\
\Rightarrow\text{Thus, dependent} \\
 \\
\mathbb P(M \vert I) &\stackrel{?}{=} \mathbb P(M) \\
0.46 &\ne 0.4 \\
\Rightarrow \text{Thus, dependent}
\end{align}
$$

_Example_: Using independence to simplify calculations.
If A, B independent $\rightarrow \mathbb P(A\cap B)=\mathbb P(B)\mathbb P(A\vert B)=\mathbb P(B)\mathbb P(A)$ 
Roll a die 4 times. Assuming the rolls are independent, what is the probability of obtaining at least one 6?
$$
\begin{align}
\mathbb P(\text{at least one 6})&=1-\mathbb P(\text{no 6s}) \\
&= 1-(\mathbb P(\text{no 6 on roll 1})\cdot \mathbb P(\text{no 6 on roll 2}) \cdot \mathbb P(\text{no 6 on roll 3}) \cdot\mathbb P(\text{no 6 on roll 4})) \\
&= 1 - [(\frac{5}{6})(\frac{5}{6})(\frac{5}{6})(\frac{5}{6})] \\
&= 1-(\frac{5}{6})^4 \\
&= 0.518
\end{align}
$$

What about at least two 6s?
P(at least two 6)=P(two 6s)+P(three 6s)+P(four 6s)
P(at least 2) = ??
P(at least 3) = ??
P(at least 4) = (1/6 )^ 4 easy!

How many 2 6s (out of total (6^4=1296))?
XX66
66XX
X6X6
6X6X
...
There are 25 possible choices for the X's (5^2 = 25)
There are 6 possible variations with 2 6s (4 choose 2 = 6)
25 * 6=150

How many 3 6s
How many variations contain 3 6s
X666
...
6X66 (4 choose 1 = 4)
There are 5 possible choices for the X's (5^1 = 5)
5 * 4 = 20

combinations that satisfy our problem=150+20+1=171
171/1296=0.1319444=13.19%
We have unknowingly discovered the binomial distribution! We won't talk about it right now though.

## Independent vs Disjoint
Note: __Independent $\ne$ Disjoint!!!__

| Independent                                                 | Disjoint                                                                                                 |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| ![[independent.png\|200]]                                   | ![[disjoint.png\|200]]                                                                                   |
| $\mathbb P(A\cap B)=\mathbb P(A)\mathbb P(B)$               | $\mathbb P(A\cap B)=\mathbb P(\emptyset)=0$                                                              |
| This can never be 0! You cannot visually draw independence. | However, note that the probability of A and B are not 0.<br>In fact, disjoint always implies dependence! |
