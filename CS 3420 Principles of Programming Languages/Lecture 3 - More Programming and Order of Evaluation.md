---
tags:
  - Notes
  - CS3420
---
# More Programming and Order of Evaluation
## Functions
Recall
```ocaml
let plus_two n = n + 2;;
plus_two 17;;
(* - : int = 19 *)
```
### Nameless
There's also __nameless functions__, or _lambda terms_
```ocaml
fun n -> n + 2;;        (* nameless function *)
(fun n -> n + 2) 17;;   (* automatically using the nameless function *)
(* - : int = 19 *)
```

```ocaml
let plus_two n = n + 2;;
(* val plus_two : int -> int = < fun> *)
plus_two 17;;
(* - : int = 19 *)

let plus_two = fun n -> n + 2;;
(* val plus_two : int -> int = < fun> *)
plus_two 14;;
(* - : int = 16 *)
```
The first definition is just syntactic sugar for the second!

```ocaml
(fun x -> x * 3) 5;; (* an application *)
(* - : int = 15 *)
((fun y -> y +. 2.0), (fun z -> z * 3));; (* as data*)
(* - : (float -> float) * (int -> int) = (<fun>, <fun>) *)
```
Note: in `fun v -> exp(v)`, scope of variable is only the body `exp(v)`.
### More than One Argument
```ocaml
let add_three x y z = x + y + z;;
(* val add_three : int -> int -> int -> int = <fun> *)
let t = add_three 6 3 2;;
(* val t : int = 11 *)
let add_three = fun x -> (fun y -> (fun z -> x + y + z));
(* val add_three : int -> int -> int -> int = <fun> *)
```
Again, the first declaration is just syntactic sugar for the second.

```ocaml
let add_three x y z = x + y + z;;
(* val add_three : int -> int -> int -> int = <fun> *)
```
What is the value of `add_three`?
Let $\rho_{\text{add\_three}}$ be the environment before the declaration.
Remember: `let add_three = fun x -> (fun y -> (fun z -> x + y + z));;`
Value: $<x\to \text{fun } y\to(\text{fun } z\to x+y+z),\ \rho_{\text{add\_three}}>$
### Partial Applications
```ocaml
let add_three x y z = x + y + z;;

let h = add_three 5 4;;
(* val h : int -> int = <fun> *)
h 3;;
(* - : int = 12 *)
h 7;;
(* - : int = 16 *)
```
Partial applications are also called __sectioning__. Essentially, you declare another function that has some of the function variables already declared. So, `h 3` is equal to `add_three 5 4 3` since `h` already declared `x` and `y` as `5` and `4` respectively.
### Functions as Arguments
```ocaml
let thrice f x = f(f (f x));;
(* val thrice : ('a -> 'a) -> 'a -> 'a = <fun> *)

let g = thrice plus_two;;
(* val g : int -> int - <fun> *)
g 4;;
(* - : int = 10 *)

thrice (fun s -> "Hi!" ^ s) "Good-bye!";;
(* - : string = "Hi! Hi! Hi! Good-bye!" *)
```
With `g`, it's equal to `f(f (f x) = 2+(2+(2+4))`
With the `thrice` string, it's equal to doing `"Hi!"` thrice, with `^` meaning concatenating, and then `^ "Good-bye!"`.
## Tuples
As values,
```ocaml
let s = (5, "hi", 3.2);;
(* val s : int * string * float = (5, "hi", 3.2) *)
```
which adds to the environment like
$$\begin{align}
\rho_{8} = \{&s\to(5,\text{"hi"},3.2)  \\
& c\to 4, \text{test}\to 3.7,\\
&a\to 1, b\to 5 \}
\end{align}$$
### Pattern Matching (Destructuring)
Pattern matching with tuples
```ocaml
let (a,b,c) = s;; (* (a,b,c) is a pattern *)
(*
val a : int = 5
val b : string = "hi"
val c : float = 3.2
*)
let x = 2, 9.3;; (* tuples don't require parenthesis in OCaml *)
(* val x : int * float = (2, 9.3) *)
```
### Nested Tuples
Tuples can be nested
```ocaml
let d = ((1, 4, 62), ("bye", 15), 73.95);;
(*
val d : (int * int * int) * (string * int) * float = 
	(1, 4, 62), ("bye", 15), 73.95)
*)
```
and so can patterns
```ocaml
let (p, (st,_), _) = d;; (* _ matches all, binds nothing *)
(*
val p : int * int * int = (1, 4, 62)
val st : string = "bye"
*)
```
### Functions on Tuples
```ocaml
let plus_pair (n,m) = n + m;;
(* val plus_pair : int * int -> int = <fun> *)
plus_pair (3,4);;
(* - : int = 7 *)
let double x = (x,x);;
(* val double : 'a -> 'a * 'a = <fun> *)
double 3;;
(* - : int * int = (3, 3) *)
double "hi";;
(* - : string * string = ("hi", "hi") *)
```
### Curried vs Uncurried
Recall
```ocaml
val add_three : int -> int -> int -> int = < fun>>
```
How does it differ from
```ocaml
let add_triple (u,v,w) = u +v + w;;
(* val add_triple : int * int * int -> int = <fun> *)
```
- `add_three` is __curried__
- `add_triple` is **uncurried**

```ocaml
add_triple (6,3,2);;
(* - : int = 11 *)
add_triple 5 4;;
(*
Characters 0-10:
	add_triple 5 4;;
This function is applied to too many arguments, maybe you forgot a `';
*)
fun x -> add_triple (5,4,x);;
(* : int -> int = <fun> *)
```
## Match
```ocaml
let triple_to_pair triple =
	match triple with 
	| (0, x, y) -> (x, y)
	| (x, 0, y) -> (x, y)
	| (x, y, _) -> (x, y);;
(* val triple_to_pair : int * int * int -> int * int = <fun> *)
```
- Each clause: pattern on left, expression on right
- Each `x,y` has scope of only its clause
- Use first matching clause
## Closures
A __closure__ is a pair of an environment an association of a pattern (e.g. $(v_{1},\dots,v_{n})$ giving the input variables) with an expression (the function body), written:
$$<(v_{1},\dots,v_{n})\to \exp,\ \rho>$$
Where $\rho$ is the environment in effect when the function is defined (for a simple function).

Assume $\rho_{\text{plus\_pair}}$ was the environment just before `plus_pair` defined.
The closure for `fun (n,m) -> n+m`:
$$<(n,m)\to n+m,\ \rho_{\text{plus\_pair}}>$$
Environment just after `plus_pair` defined:
$$\{ \text{plus\_pair}\to(n,m)\to n+m,\ \rho_{\text{plus\_pair}} \}+\rho_{\text{plus\_pair}}$$
## Evaluation
Evaluation uses an environment $\rho$.
- To evaluate a (simple) _declaration_ `let x = e`
	- Evaluate expression $e$ in $\rho$ to value $v$
	- Update $\rho$ with $x\to v:\ \{ x\to v \}+\rho$

- Update: $\rho_{1}+\rho_{2}$ has all the binding in $\rho_{1}$ and all those in $\rho_{2}$ that are not rebound in $\rho_{1}$
$$\{ x\to 2 ,y\to3, a\to \text{"hi"}\} + \{ y\to 100, b\to 6 \} = \{ x\to 2, y\to 3, a\to \text{"hi"},b\to 6 \}$$
- A _constant_ evaluates to itself, including primitive operators like $+$ and $=$.
	- $\text{Eval }(c,\rho)\implies \text{Val }c$
- To evaluate a _variable_, look it up in $\rho: \rho(v)$
	- $\text{Eval }(v,\rho)\implies \text{Val }(\rho(v))$
- To evaluate a _tuple_ $e_{1},\dots,e_{n}$
	- Evaluate each $e_{i}$ to $v_{i}$ right to left
	- Then make value $v_{1},\dots,v_{n}$
$$
\begin{align}
\text{Eval}((e_{1},\dots,e_{n}),\rho) &\implies \text{Eval}((e_{1},\dots,\text{Eval}(e_{n},\rho)),\rho) \\
&\implies \text{Eval}((e_{1},\dots,e_{i},\text{Val}_{i+1},\dots,\text{Val }v_{n}),\ \rho) \\
&\implies \text{Eval}((e_{1},\dots,\text{Eval}(e_{i},\rho),\text{Val }v_{i+1},\dots,\text{Val } v_{n}),\ \rho) \\
&\implies \text{Eval}((\text{Val } v_{1},\dots, \text{Val } v_{n}),\ \rho) \\
&\implies \text{Val }(v_{1},\dots,v_{n})
\end{align}
$$
- To evaluate uses of _+_, _-_, _etc_, evaluate arguments, then do operation $\odot$ (+, -, * , +., ... )
$$
\begin{align}
\text{Eval}(e_{1}\odot e_{2},\ \rho) &\implies \text{Eval}(e_{1}\odot\text{Eval}(e_{2},\ \rho),\ \rho) \\
&\implies \text{Eval}(e_{1}\odot \text{Val } e_{2},\ \rho) \\
&\implies \text{Eval}(\text{Eval}(e_{1},\ \rho)\odot\text{Val }v_{2},\ \rho) \\
&\implies \text{Eval}(\text{Val }v_{1}\odot \text{Val }v_{2}) \\
&\implies \text{Val }(v_{1} \odot v_{2})
\end{align}
$$
- _Function expression_ evaluates to its closure
	- $\text{Eval }(\text{fun }x\to e,\ \rho)\implies \text{Val }\mathopen<x\to e,\ \rho \mathclose>$
- To evaluate a _local declaration_: `let x = e1 in e2`
	- Evaluate $e_1$ to $v$, then eval $e_{2}$ using $\{ x \to v \}+\rho$
$$
\begin{align}
\text{Eval}(\text{let }x=e_{1} \text{ in } e_{2},\ \rho) &\implies \text{Eval}(\text{let }x=\text{Eval}(e_{1},\ \rho) \text{ in } e_{2},\ \rho) \\
&\implies \text{Eval}(\text{let }x=\text{Val } v \text{ in } e_{2},\ \rho) \\
&\implies \text{Eval}(e_{2},\ \{ x\to v \}+\rho)
\end{align}
$$
- To evaluate a _conditional expression_: `if b then e1 else 2`
	- Evaluate $b$ to a value $v$
	- If $v$ is True, evaluate $e_{1}$
	- If $v$ is False, evaluate $e_{2}$
$$
\begin{align}
\text{Eval}(\text{if }b\text{ then }e_{1} \text{ else } e_{2},\ \rho) &\implies \text{Eval}(\text{if Eval}(b,\ \rho) \text{ then } e_{1} \text{ else } e_{2},\ \rho) \\
\text{Eval}(\text{if Val true then } e_{1} \text{else } e_{2},\ \rho) &\implies \text{Eval}(e_{1},\ \rho) \\
\text{Eval}(\text{if Val false then } e_{1} \text{else } e_{2},\ \rho) &\implies \text{Eval}(e_{2},\ \rho)
\end{align}
$$
- Given application expression `f e`
	- In OCaml, evaluate $e$ to $v$
	- In environment $\rho$, evaluate left term to closure, $c = <(x_{1},\dots,x_{n})\to b,\ \rho'>$
		- $(x_{1},\dots,x_{n})$ variables in (first argument)
		- $v$ must have form $(v_{1},\dots,v_{n})$
	- Update the environment $\rho'$ to $\rho''=\{ x_{1}\to v_{1},\dots,x_{n}\to v_{n} \}+\rho'$
	- Evaluate body $b$ in environment $\rho''$

_Example_:
Given the environment of `plus_x`
$$\rho = \{ \text{plus\_x}\to <y\to y+x,\ \rho_{\text{plus\_x}}>,\dots,y\to 19, x\to 17, z\to 3,\dots \}$$
where $\rho_{\text{plus\_x}}=\{ x\to 12,\dots, y\to 24 \}$
- Eval(plus_x z, p) => Eval(plus_x (Eval(z, p)), p) =>
$$
\begin{align}
\text{Eval}(\text{plus\_x } \textcolor{lime}{z},\ \rho) &\implies \text{Eval}(\text{plus\_x }(\textcolor{lime}{\text{Eval}(z,\ \rho)}),\ \rho) \\
&\implies \text{Eval}(\textcolor{orange}{\text{plus\_x }}(\textcolor{lime}{\text{Val } 3}),\ \rho) \\
&\implies \text{Eval}(\textcolor{orange}{(\text{Eval}(\text{plus\_x},\ \rho)) }\ (\text{Val } 3),\ \rho) \\
&\implies \text{Eval}((\textcolor{orange}{ \text{Val}\mathopen< y\to y+x,\ \rho_{\text{plus\_x}}\mathclose>})\ (\text{Val } 3),\ \rho) \\
&\implies \text{Eval}(y+\textcolor{aqua}{x},\ \{ y\to 3 \}+\rho_{\text{plus\_x}}) \\
&\implies \text{Eval}(y+\textcolor{aqua}{\text{Eval}(x,\ \{ y\to 3 \}+\rho_{\text{plus\_x}})},\ \{ y\to 3 \}+\rho_{\text{plus\_x}}) \\
&\implies \text{Eval}(\textcolor{violet}{y}+\textcolor{aqua}{\text{Val }12},\ \{ y\to 3 \}+\rho_{\text{plus\_x}}) \\
&\implies \text{Eval}(\textcolor{violet}{\text{Eval}(y, \{ y\to 3 \}+\rho_{\text{plus\_x}})}+\text{Val }12,\ \{ y\to 3 \}+\rho_{\text{plus\_x}}) \\
&\implies \text{Eval}(\textcolor{violet}{\text{Val }3}+\text{Val }12,\ \{ y\to 3 \}+\rho_{\text{plus\_x}}) \\
&\implies \text{Eval}(\text{Val }3+\text{Val }12,\ \{ y\to 3 \}+\rho_{\text{plus\_x}}) \\
&\implies \text{Val }(3+12)=\text{Val }15
\end{align}
$$