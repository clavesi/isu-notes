---
tags:
  - Notes
  - STAT330
---
# Permutations
The permutation number gives us the number of ways to select $k$ objects from $n$ when we have an ordered sample, _without_ replacement.

With replacement is easy.
_Example_: A box has $n$ items numbered $1,\dots,n$. Draw $k$ items with replacement (a number can be drawn twice).
	_Sample space:_ $\Omega =\{ (x_{1},\dots,x_{k}):x_{i}\in \{ 1,\dots,n \} \}$
What is $|\Omega|$?
	Multiplication principle: $|\Omega|=n\cdot n\cdot \dots n=n^k$
## Ordered Without Replacement
_Example_: A box has $n$ items numbered $1,\dots n$. Select $k$ items _without_ replacement. This means once a number is chosen, it can't be selected again.
_Sample space_: $\Omega=\{ (x_{1},\dots,x_{k}):x_{i}\in \{ 1,\dots,n \},x_{i}\ne x_{j} \}$
What is $|\Omega|$
Break it down
- $n$ possibilities for $x_{1}$
- $n-1$ possibilities for $x_{2}$
- $n-2$ possibilities for $x_{3}$
	...
- $n-(k-1)$ possibilities for $x_{k}$
Multiplication principle: $|\Omega|=n \cdot (n-1) \cdot (n-2) \dots (n-(k-1))=\frac{n!}{(n-k)!}$
## Permutations
A __permutation__ is an ordering of $k$ distinct objects chosen from $n$ objects. This is another name for the ordered without replacement scenario.

_Theorem_:
$P(n,k)$ called the _permutation number_, is the number of permutations of $k$ distinct objects out of $n$ objects.
$$P(n,k)=\frac{n!}{(n-k)!}$$

_Example_: Out of a group of 10 students, I choose 3 distinct students to give prizes to. How many ways can I select 3 students?
$n$ = 10      $k$=3
$$
\begin{aligned}
P(n,k)&=\frac{n!}{(n-k)!}\\
P(10,3)&=\frac{10!}{(10-3)!}\\
&= \frac{10!}{7!}\\
&= \frac{10\cdot 9 \cdot 8 \cdot \cancel{7!}}{\cancel{7!}}\\
&=10 \cdot 9 \cdot 8\\
&= 720
\end{aligned}
$$

_Example_: University phone exchange starts with 641 - \_ \_ \_ \_
What is the probability that a randomly selected phone number contains 7 distinct digits?
_Sample space_: (All possibilities for 4 chosen numbers)
$|\Omega|=\underline{10} \, \underline{10}\,\underline{10}\, \underline{10} \Longrightarrow |\Omega|=10^4$
_Event_: (4 chosen numbers are distinct - no repeats!)
$|A| = n=7 \quad k=4$    (note: 10 digits - 3 already given = 7, the 7 is not that it's 7 digits long)
$$P(7,4)=\frac{7!}{3!}=\frac{7 \cdot 6 \cdot 5 \cdot 4 \cdot \cancel{3!}}{\cancel{3!}}=840$$
$$\mathbb P(A)=\frac{|A|}{|\Omega|}=\frac{840}{10^4}=0.084$$