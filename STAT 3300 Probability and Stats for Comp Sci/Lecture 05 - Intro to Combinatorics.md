---
tags:
  - Notes
  - STAT330
---
# Intro to Combinatorics
We will look at:
1. The Classical Definition of Probability
2. The Multiplication Rule
3. Ways to select objects
## Equally Likely Outcomes
_Example_: There are 4 chips in a box. 1 chip is defective. Randomly draw a chip from the box. What is the probability of selecting the defective chip?
- Common sense: 25%
- Using probability theory
	__Sample space__: 
	$\Omega=\{ g_{1},g_{2},g_{3},g_{4} \}$
	$|\Omega|=4$
	__Event__:
	$A$ = draw defective chip = $\{d\}$
	$|A|=1$
	__Probability of event__: $\mathbb P(A) = \frac{|A|}{|\Omega|}=\frac{1}{4}$

__Theorem__
If events in sample space are equally likely (i.e. $\mathbb P(\{\omega\})$) is same for all $\omega \in \Omega$, then the probability of an event $A$ is given by:
$$\mathbb P(A)=\frac{|A|}{|\Omega|}$$
where $|A|$ is the number of elements in set $A$ (cardinality of A).

_Example_: There are 4 chips in a box. 1 chip is defective. Randomly draw 2 chips from the box. What is the probability that the defective chip is among the 2 chosen?
	__Sample space__: 
	$\Omega=\{ \{ g_{1}, g_{2} \}, \{ g_{1}, g_{3} \}, \{ g_{1}, d \}, \{ g_{2}, g_{3} \} ,\{ g_{2}, d \}, \{ g_{3}, d \}   \}$
	$|\Omega|$=6
	__Event__:
	$A$ = defective chip is among the 2 chips drawn
	= $\{ \{ g_{1}, d \}, \{ g_{2}, d \}, \{ g_{3, d} \} \}$
	$|A|$=3
	__Probability of event__: $\mathbb P(A) = \frac{|A|}{|\Omega|}=\frac{3}{6}=\frac{1}{2}$

## Multiplication Principle
If a complex action can be broken down into a series of $k$ component actions, performed one after the other where
- first action can be performed in $n_{1}$ ways
- second action can be perform in $n_{2}$ ways
- last action can be performed in $n_{k}$ ways
Then the complex action can performed in $n_{1}n_{2}\dots n_{k}$ ways.

_Example_: Your friend owns 4 shirts (red, blue, green, white) and 2 pants (blue, black). What are all the ways he can create an outfit by choosing a shirt and pants to wear?
$n_{1} = 4$
$n_{2} = 2$
$4 \cdot 2 = 8$

_Example_: Suppose license plates are created as a sequence of 3 letters followed by 3 numbers. What is $|\Omega|$? (i.e. how many license plates are in the sample space?)
$26 \ 26 \ 25 \quad 10 \ 10 \ 10$
$26^3\cdot 10^3$
## Sample Selection
Imagine picking $k$ objects from a box containing $n$ objects
### Definitions
__with replacement__: After each selection, the object is put back in the box. It is possible to select the same object multiple times in the $k$ selections.

__without replacement__: After each selection, the object is removed from the box. Cannot select the same object again.

__ordered sample__: Order of selected objects matters.
Example: Passwords abc1 $\ne$ c1ba

__unordered sample__: Order of selected objects doesn't matter
Example: Selecting people for a study. (Mary, John, Susan) = (Susan, Mary, John)
### 3 Main Scenarios
There are 3 main scenarios we will deal with. Suppose a box contains the letters $a$, $b$, and $c$.
1. Ordered with replacement
	_Example_: Select 2 letters where repeat letters are allowed
	$\Omega=\{ (a,a), (b,b), (c,c), (a,b), (b,a), (a,c), (c,a), (b,c),(c,b) \}$
	$|\Omega|=9$
1. Ordered without replacement
	_Example_: Select 2 letters where repeat letters _aren't_ allowed.
	$\Omega=\{ (a,b),(b,a),(a,c),(c,a),(b,c),(c,b) \}$
	$|\Omega|=6$
1. Unordered without replacement
	_Example_: Consider $a$, $b$, $c$ to be people, and you select 2 of them to be in your study. (Repeat letters aren't allowed)
	$\Omega = \{ \{ a,b \}, \{ a,c \}, \{ b,c \} \}$
	$|\Omega|=3$
	Here $\{ a,b \}$ is the same as $\{ b,a \}$, so we only write one of them in the sample space.

__Ultimately, we want to count up $|\Omega|$ for these scenarios.__