---
tags:
  - Notes
  - STAT330
---
# Law of Total Probability
## Tree Diagram
_Example_: Suppose you randomly select one of 3 boxes, and then randomly select a coin from inside the box. The contents of the boxes are:
- Box 1: 2 gold coins, 1 silver coin
- Box 2: 3 gold coins
- Box 3: 1 gold coin, 4 silver coins
Let events $B_{i}=i^{th}$ box is selected for $i=1,2,3$, 
$G=$ gold coin selected and $S=$ silver coin selected

A tree diagram shows all possible outcomes of step-wise procedures
TREE DIAGRAM PICTURE
$\mathbb P(B_{i})=\frac{1}{3}$ for $i=1,2,3$
$\mathbb P(G\vert B_{1})=\frac{2}{3}, \mathbb P(S \vert B_{1})=\frac{1}{3}$
$\mathbb P(G\vert B_{2})=1$
$\mathbb P(G\vert B_{3})=\frac{1}{5}, \mathbb P(\vert B_{3})=\frac{4}{5}$

What is the probability of choosing a gold coin $\mathbb P(G)$?
- What are the total different paths to get to gold coin?
$(B_{1}\cap G)\cup (B_{2} \cap G)\cup(B_{3}\cap G)$
- These are disjoint events
$$
\begin{align}
\mathbb P(G)&=\mathbb P(B_{1}\cap G)+\mathbb P(B_{2}\cap G)+ \mathbb P(B_{3}\cap G) \\
&= \mathbb P(B_{1})\mathbb P(G\vert B_{1}) + \mathbb P(B_{2})\mathbb P(G\vert B_{2}) + \mathbb P(B_{3})\mathbb P(G\vert B_{3}) \\
&= \frac{1}{3}\cdot\frac{2}{3} + \frac{1}{3}\cdot1 + \frac{1}{3}\cdot\frac{1}{5} \\
&= 0.622
\end{align}
$$
This calculation is done using __Law of Total Probability__
## Law of Total Probability
_Definition_: A collection of events $B_{1},\dots,B_{k}$ is a __cover__ or __partition__ of $\Omega$ if
1. the events are pairwise disjoint $(B_{i}\cap B_{j}\ne \emptyset \ \text{for} \ i\ne j)$, and
2. the union of events if $\Omega$ $(\cup_{i=1}^kB_{i}=\Omega)$
We can represent a cover using a Venn diagram:
VENN DIAGRAM PICTURE

_Theorem_ (Law of Total Probability)
If the collection of events $B_{1},\dots,B_{k}$ is a cover of $\Omega$, and $A$ is an event, then
$$\mathbb P(A)=\sum_{i=1}^{k}\mathbb P(A \vert B_{i})\mathbb P(B_{i})$$
Proof:
- $A=(B_{1}\cap A)\cup\dots\cup(B_{k}\cap A)$
- $\mathbb P(A)=\mathbb P(B_{1}\cap A)+\dots+\mathbb P(B_{k}\cap A)=\mathbb P(A\vert B_{1})\mathbb P(B_{1})+\dots+\mathbb P(A\vert B_{k})\mathbb P(B_{k})$

_Example_: Given two boxes. Box 1 has 3 red marbles and 2 blue marbles. Box 2 has 2 red marbles and 8 blue marbles. What is the probability I draw a red marble?
$$
\begin{align}
\mathbb P(B_{1})&=\frac{1}{2}, \mathbb P(B_{2})=\frac{1}{2} \\
\mathbb P(R\vert B_{1})&=\frac{3}{5} \\
\mathbb P(R\vert B_{2})&=\frac{1}{5} \\
\text{Thus,} \\
\mathbb P(R)&= P(B_{1})\mathbb P(R\vert B_{1}) + \mathbb P(B_{2})\mathbb P(R\vert B_{2})\\
&= \frac{1}{2}\cdot\frac{3}{5} + \frac{1}{2}\cdot\frac{1}{5} \\
&=\frac{2}{5}
\end{align}
$$

Now, a coin is flipped. You don't know which side it lands on, but, a red marble is pulled. What is the probability that it came from box one ($\mathbb P(B_{1} \vert R)$)?

This is the reverse of what we know how to do ($\mathbb P(R\vert B_{1})$), so how can we flip it? We use [[Lecture 12 - Bayes' Rule]] which we learn next lecture!
___
_Example_: 
Each component in the system has a $\mathbb P(C_{i})=0.92$. Calculate the system's reliability.
![[LoTP circuit.png|500]]
- A and B in series (let's call this H)
$\mathbb P(A\cap B)=0.92^2=.8464$
- D and E in parallel
$\mathbb P(D\cup E)=1-(1-.92)\cdot(1-.92)=1-.08^2=.9936$
- C in series with parallel D and E (let's call this F)
$\mathbb P(F)=.92\cdot.9936=.9141$
- Thus, the probability the system works is
$\mathbb P(\text{system works})=1-\mathbb P(\bar{H})\cdot\mathbb P({\bar{F}})=1-(1-.8464)\cdot(1-.9141)=\boxed{0.9868}$
