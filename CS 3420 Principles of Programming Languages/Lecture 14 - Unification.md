---
tags:
  - Notes
  - CS3420
---
# Unification
__Terms__ made from _constructors_ and _variables_ (for the simple first order case)
- Constructors may be applied to arguments (other terms) to make new terms.
- Variables and constructors with no arguments are base cases
- Constructors applied to different number of arguments (_arity_) considered different
- _Substitution_ of terms for variables

Why Unification?
- One of two essential logic programming techniques! (other is pattern matching)
- The unification algorithm systematically matches logical expressions by substituting variables, ensuring consistency in AI-based reasoning. Its applications span rule-based systems, expert systems, and NLP grammar parsing, making it an essential tool for AI-driven development.

It's used for
- Type inference and type checking
- Pattern matching like in OCaml
	- Can use a simplified version of an algorithm
- Logic Programming like in Prolog
- Simple parsing

Simple Implementation Background
```ocaml
type term = Variable of string
			| Const of (string * term list)
let x = Variable "'a";;
let tm = Const ("2", []);;

let rec subst var_name residue term =
	match term
	| Variable name -> if var_name = name then residue else term
	| Const (c, tys) -> Const (c, List.map(subst var_name residue tys));;
```
## Unification Problem
Given a set of pairs of term ("equations")
$$\{ (s_{1},s_{2}),(s_{2},t_{2}),\dots,(s_{n},t_{n}) \}$$
(the __unification problem__) does there exist a substitution $\sigma$ (the __unification solution__) of terms for variables such that
$$\sigma(s_{i})=\sigma(t_{i}), \quad \forall i\in\mathbb Z^+$$
## Unification Algorithm
Let $S=\{ (s_{1},s_{2}),(s_{2},t_{2}),\dots,(s_{n},t_{n}) \}$ be a unification problem.
Case $S=\{  \}: \text{Unif}(S)$ is the identity function (i.e. no substitution)
Case $S=\{ (s,t) \}\cup S'$: Four main steps
1. __Delete__: if $s=t$ (they're the same term) then $\text{Unif}(S)=\text{Unif}(S')$
2. __Decompose__: if $s=f(q_{1},\dots,q_{m})$ and $t=f(r_{1},\dots,r_{m})$ (same $f$ and $m$!), then $\text{Unif}(S)=\text{Unif}(\{ (q_{1},r_{1}),\dots,(q_{m},r_{m}) \}\cup S')$
3. __Orient__: if $t=x$ is a variable, and $s$ is not a variable, $\text{Unif}(S)=\text{Unif}(\{ (x=s) \}\cup S')$
4. __Eliminate__: if $s=x$ is a variable, and $x$ does not occur in $t$ (the occurs check), then
	1. Let $\varphi=\{ x\rightarrow t \}$
		1. $\text{Unif}(S)=\text{Unif}(\varphi(S'))\circ\{ x\rightarrow t \}$
	2. Let $\psi=\text{Unif}(\varphi(S'))$
	3. $\text{Unif}(S)=\{ x\rightarrow \psi(t) \}\circ \psi$
		1. Note: $\{ x\rightarrow a \}\circ \{ y\rightarrow b \}=\{ y\rightarrow(\{ x\rightarrow b \}(b)) \}\circ\{ x\rightarrow a \}$ if $y$ not in $a$
### Example
$x,y,z$ variables and $f,g$ constructors
$$\text{Unif}\{ (f(x) = f(g(f(z),y))), (g(y,y)=x) \}=?$$
Pick a pair: $(g(y,y)=x)$
Orient: $(x=g(y,y))$
Then
$$\text{Unif}\{ (f(x) = f(g(f(z),y))), (x=g(y,y)) \}=?$$
by orient.
$\text{Unif}\{ (f(x) = f(g(f(z),y))), (x=g(y,y)) \}$ is non-empty.
Pick a pair: $(x=g(y,y))$
Eliminate $x$ with substitution $\{ x\rightarrow g(y,y) \}$
- Check: $x$ not in $g(y,y)$
$$
\begin{align}
\text{Unify }\{ (f(x)=f(g(f(z),y))), (x=g(y,y)) \}&=\\
&= \text{Unify }\{ (f(g(y,y))=f(g(f(z),y))) \}\circ \{ x\rightarrow g(y,y) \}
\end{align}
$$

$\{ (f(g,y))=f(g(f(z),y)) \}$ is non-empty.
Pick a pair: $(f(g(y,y))=f(g(f(z),y)))$
Decompose: $(f(g(y,y))=f(g(f(z),y)))$ becomes $\{ (g(y,y)=g(f(z),y)) \}$
$$
\begin{align}
\text{Unify }\{ (f(g(y,y))=f(g(f(z),y))) \}\circ \{ x\rightarrow g(y,y) \}&= \\
&= \text{Unify } \{ (g(y,y)=g(f(z),y)) \}\circ \{ x\rightarrow g(y,y) \}
\end{align}
$$
$\{ (g(y,y)=g(f(z),y)) \}$ is non-empty
Pick a pair: $(g(y,y)=g(f(z),y))$
Decompose: $(g(y,y)=g(f(z),y))$ becomes $\{ (y=f(z)); (y=y) \}$
$$
\begin{align}
\text{Unify } \{ (g(y,y)=g(f(z),y)) \}\circ \{ x\rightarrow g(y,y) \}&= \\
&= \text{Unify }\{ (y=f(z));(y=y) \}\circ \{ x\rightarrow g(y,y) \}
\end{align}
$$
$\text{Unify }\{ (y=f(z));(y=y) \}\circ \{ x\rightarrow g(y,y) \}$ is non-empty
Pick a pair: $(y=f(z))$
Eliminate $y$ with $\{ y\rightarrow f(z) \}$
$$
\begin{align}
\text{Unify }\{ (y=f(z));(y=y) \}\circ \{ x\rightarrow g(y,y) \}&= \\
&=\text{Unify }\{ (f(z)=f(z)) \}\circ (\{ y\rightarrow f(z) \}\circ\{ x\rightarrow g(y,y) \}) \\
&= \text{Unify } \{ (f(z)=f(z)) \}\circ \{ y\rightarrow f(z); x\rightarrow g(f(z),f(z)) \}
\end{align}
$$
$\{ (f(z)=f(z)) \}$ is non-empty
Pick a pair: $(f(z)=f(z))$
Delete
$$
\begin{align}
\text{Unify } \{ (f(z)=f(z)) \}\circ \{ y\rightarrow f(z); x\rightarrow g(f(z),f(z)) \}&=\\
&= \{  \}\circ\{ y\rightarrow f(z);x\rightarrow g(f(z),f(z)) \}
\end{align}
$$
$\{  \}$ is empty
$\text{Unify }\{  \}$ is identity function
$$\{  \}\circ\{ y\rightarrow f(z);x\rightarrow g(f(z),f(z)) \}=\{ y\rightarrow f(z);x\rightarrow g(f(z),f(z)) \}$$
Finally
$$
\begin{align}
\text{Unif}\{ (f(x) = f(g(f(z),y))), (g(y,y)=x) \} &= \{ y \rightarrow f(z); x \rightarrow g(f(z),f(z)) \} \\
 \\
f(x) &= f(g(f(z),y)) \\
\rightarrow f(g(f(z),f(z))) &= f(g(f(z),f(z))) \\
 \\
g(y,y) &= x \\
\rightarrow g(f(z),f(z)) &= g(f(z), f(z))
\end{align}
$$
### Examples of Failure
#### Decompose
$\text{Unif}\{ (f(x,g(y))=f(h(y),x)) \}$
Decompose: $f(x,g(y))=f(h(y),x)$
$=\text{Unif}\{ (x=h(y)),(g(y)=x) \}$
Orient: $(g(y)=x)$
$=\text{Unif}\{ (x=h(y)), (x=g(y)) \}$
Eliminate: $(x=h(y))$
$=\text{Unif}\{ (h(y)=g(y)) \}\circ \{ x\rightarrow h(y) \}$
There's no rule to apply! Decompose fails!
#### Occurs Check
$\text{Unif}\{ (f(x,g(x))=f(h(x),x)) \}$
Decompose: $(f(x,g(x))=f(h(x),x))$
$=\text{Unif}\{ (x=h(x)),(g(x)=x) \}$
Orient: $(g(x)=x)$
$=\text{Unif}\{ (x=h(x)),(x=g(x)) \}$
Again, no rules apply!
### Tricks for Efficient Unification
- Don't return substitution, rather do it incrementally
- Make substitution be constant time
	- Requires implementation of terms to use mutable structures (or possibly lazy structurs)
	- We won't discuss these