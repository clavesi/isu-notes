---
tags:
  - Notes
  - STAT330
---
# Kolmogorov's Axioms
$\mathbb P(A)$ is the probability that event $A$ occurs.

We want to assign probabilities to events as a measure of their likelihood of occurring.

A _probability model_ is an assignment of numbers $\mathbb P(A)$ to event $A \subseteq \Omega$ such that __Kolmogorov's axioms__ are satisfied.

Kolmogorov's Axioms
1. $0 \le \mathbb P(A) \le 1 \, \text{for all} \, A$
2. $\mathbb P(\Omega)=1$
3. If $A_{1}, A_{2}, A_{3},\dots$ are pairwise disjoint, then $\mathbb P(A_{1}\cup A_{2}\cup\dots)=\mathbb P(A_{1})+\mathbb P(A_{2})+\dots=\sum_{i}^{}\mathbb P(A_{i})$

These axioms give the logical framework that probability assignments must follow, but they don't tell us what probabilities to assign to event.
_Example_: Draw a single card from a standard deck of playing cards: $\Omega=\{\text{red},\ \text{black}\}$. Two different probability models are

| Model 1                       | Model 2                       |
| ----------------------------- | ----------------------------- |
| $\mathbb P(\Omega)=1$         | $\mathbb P(\Omega)=1$         |
| $\mathbb P(\text{red})=0.5$   | $\mathbb P(\text{red})=0.3$   |
| $\mathbb P(\text{black})=0.5$ | $\mathbb P(\text{black})=0.7$ |
Both are _valid_ probability models. However, real world experience tells us that model 1 is more accurate for this scenario.

## Consequences of Kolmogorov's Axioms
Let $A,\ B \subseteq \Omega$
1. Probability of the Complementary Event:
	1. $\mathbb P(\bar{A})=1-\mathbb P(A)$
	2. _Corollary_: $\mathbb P(\emptyset)=0$
		1. Note that the probability of the sample space ($\Omega$) is 1 $$
		\begin{align}
		 \Omega &= A\cup \bar{A} \\
\mathbb P(\Omega) &= \mathbb P(A\cup \bar{A}) \\
1 &= \mathbb P(A) + \mathbb P(\bar{A})
		 \end{align}
		$$
2. Addition Rule of Probability
	1. $\mathbb P(A \cup B) = \mathbb P(A) + \mathbb P(B) - \mathbb P(A\cap B)$
3. If $A \subseteq B$, then $\mathbb P(A) \le \mathbb P(B)$
	1. _Corollary_: For any $A$, $\mathbb P(A) \le 1$
	2. Explained
		1. $\mathbb P(A\cup B)$
		2. $B=A\cup(B\setminus A)=A\cup(\bar{A}\cap B)$          set minus ($\setminus$)
		3. $\mathbb P(B)=\mathbb P(A)+\mathbb P(\bar{A}\cap B)$                     axiom 3
		4. $\mathbb P(\bar{A}\cap B)$ > 0                                         axiom 2
		5. then $\mathbb P(B) \ge \mathbb P(A)$

_Examples_:
Toss a coin 2 times. $A$ denotes event of heads on first toss, and $B$ the event of heads on second toss.
$\Omega=\{ hh,ht,th,tt \}$
Assume each complementary outcome in $\Omega$ is equally likely.

What're the odds of getting two heads in a row?
	1/4 since it's one of four possible outcomes.
	
What about $C$ = heads comes up first OR it comes up on second toss
	$\mathbb P(C)$ is $\mathbb P(A\cup B) = \mathbb P(A) + \mathbb (B) - \mathbb P(A \cap B) =0.5+0.5-0.25=0.75$
	Probability of C is 75%

Given that $\mathbb P$(at least one head is thrown) = 0.75
What about the set $D$ = # of heads
This would be $D = \{ 0,1,2\}$ 
Now, each event in the set is not equally likely since 0 is 25%, 1 head is 50%, and 2 is 25%. We cannot use the rule in this scenario. If we didn't know this was a coin flip or something like that, we couldn't know this events are not equally likely.