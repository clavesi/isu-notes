---
tags:
  - Notes
  - STAT330
---
x# Combinations
The combination number gives us the number of ways to choose $k$ objects from $n$ when we have an unordered sample without replacement.
## Unordered Without Replacement
Select $k$ objects out of $n$ objects with no replacement where order does not matter.
$$\Omega=\{ \{x_{1},\dots,x_{k}\}:x_{i}\in \{ 1,\dots,n \},x_{i} \ne x_{j} \}$$
To derive $|\Omega|$ for this scenario, we can go back to how it was derived for permutations (where order mattered).
1. Select $k$ objects from $n$ (order doesn't matter)
2. Order the objects (there is $k!$ ways to order objects)
$P(n,k)=\text{(number of ways to select \textit{k} objects unordered)}\cdot k!$
Number of ways to select $k$ objects unordered
$$\frac{P(n,k)}{k!}=\frac{n!}{(n-k)!k!}$$
## Combinations
A __combination__ is a subset of $k$ objects from $n$ objects. This is another name for unordered without replacement scenarios.

_Theorem_:
$C(n,k)$ called the _combination number_, is the number of combinations of $k$ objects chosen form $n$.
$$C(n,k)= {n \choose k}=\frac{n!}{(n-k)!k!}$$

_Example_: Lottery (pick-five)
The lottery picks  5 numbers from $\{ 1,\dots,49 \}$ without replacement as the winning numbers. You choose 5 numbers and win if you pick at least 3 of the winning numbers.
1. What is the probability you match all 5 winning numbers?
	_Event_: To match all 5 winning numbers we need to choose 5 numbers from the "winning" group and 0 numbers from the "non-winning" group.
$$|A|={5 \choose 5}{44 \choose 0}=\frac{5!}{(5-5)!5!}\frac{44!}{(44-0)!0!}=\frac{5!}{0!5!}\frac{44!}{44!0!}=\frac{5!}{1\cdot 5!}\frac{44!}{44!\cdot 1}=1$$
	_Sample space_: How many total ways are there to choose 5 numbers from 49 numbers (if all possibilities). This is done in
$$|\Omega|={49\choose 5}=\frac{49!}{(49-5)!5!}=\frac{49!}{44!5!}=1,906,884$$
$$\mathbb P(\text{match all})=\frac{{5 \choose 5} \cdot {44 \choose 0}}{{49 \choose 5}}=\frac{1}{1906884}=0.000005$$

2. What is the probability you win?
$$\mathbb P(\text{win})=\mathbb P(\text{match at least 3})=\mathbb P(\text{match 3})+\mathbb P(\text{match 4})+\mathbb P(\text{match 5})$$
$$
\frac{{5 \choose 3}\cdot{44 \choose 2}}{{49 \choose 5}}+\frac{{5 \choose 4} \cdot {44 \choose 1}}{{49 \choose 5}}+\frac{1}{{49 \choose 5}}\approx 0.005
$$
