---
tags:
  - Notes
  - CS3420
---
# Order of Evaluation and Recursion
## Closure Stuff
If we start in an empty environment and we execute:
```ocaml
let f = fun n -> n + 5;;
(* 0 *)
let pair_map g (n,m) = (g n, g m);;
(* 1 *)
let f = pair_map f;;
(* 2 *)
let a = f (4,6);;
(* 3 *)
```
What is the environment at `(* 0 *)`?
_Answer_: $\rho_{0}=\{ f\to \mathopen<n\to n+5,\{  \} \mathclose> \}$

What is the environment at `(* 1 *)`?
_Answer_: $$
\begin{align}
p_{1}=\{ &\text{pair\_map} \to\\
&\mathopen<g\to \text{fun }(n,m)\to(g\ n, g\ m),\\
&\{ f \to \mathopen<n\to n+5,\{  \} \mathclose>\} \mathclose>,\\
&f\to \mathopen< n\to n+5,\ \{  \}\mathclose> \}
\end{align}
$$

What is the environment at `(* 2 *)`?
_Answer_: First, we need to $\text{Eval}(\text{pair\_map } f,\ \rho_{1})$
$$
\begin{align}
\text{Eval}(\text{pair\_map } f,\ \rho_{1}) &\implies \text{Eval}(\text{pair\_map }(\text{Eval}(f,\ \rho_{1})), \rho_{1}) \\
&\implies \text{Eval}(\text{pair\_map }(\text{Val}\mathopen<n\to n+5,\ \{  \} \mathclose>),\ \rho_{1}) \\
&\implies \text{Eval}((\text{Eval}(\text{pair\_map},\ \rho_{1}))(\text{Val}\mathopen<n\to n+5,\ \{  \}\mathclose>),\ \rho_{1}) \\
&\implies \text{Eval}((\text{Val }(\mathopen<g\to \text{fun }(n,m)\to(g\ n, g\ m),\ \rho_{0}\mathclose>) \\
&\qquad\qquad\quad(\text{Val }\mathopen<n\to n+5,\ \{  \}\mathclose>)),\ \rho_{1}) \\
&\implies \text{Eval}(\text{fun }(n,m)\to(g\ n, g\ m),\ \{ g\to\mathopen<n\to n+5,\ \{  \}\mathclose> \}+\rho_{0}) \\
&\implies \text{Eval}(\text{fun }(n,m)\to(g\ n, g\ m),\\
&\qquad\qquad\quad \{ g\to\mathopen<n\to n+5,\ \{  \}\mathclose>,\ f\to\mathopen<n\to n+5,\{  \}\mathclose> \}+\rho_{0}) \\
&\implies \text{Val}(\mathopen<(n,m)\to(g\ n, g\ m),\\
&\qquad\qquad\quad \{ g\to\mathopen<n\to n+5,\ \{  \}\mathclose>,\ f\to\mathopen<n\to n+5,\{  \}\mathclose> \}\mathclose>) \\
\end{align}
$$
So, finally,
$$
\begin{align}
\rho_{2}=\{ f\to\mathopen<&(n,m)\to(g\ n,\ g\ m), \\
&\{ g\to\mathopen<n\to n+5,\ \{  \}\mathclose>, \\
&f\to\mathopen<n\to n+5,\ \{  \}\mathclose> \}\mathclose>, \\
&\text{pair\_map}\to \mathopen<g\to \text{fun }(n,m)\to(g\ n,\ g\ m), \\
&\qquad \{ f\to\mathopen<n\to n+5,\ \{  \}\mathclose> \}\mathclose>\}
\end{align}
$$
Remember, the original $f$ is now removed from $\rho_{2}$!


What is the environment at `(* 3 *)`?
_Answer_: First, evaluate `a`
$$
\begin{align}
\text{Eval}(f\ (4,6),\ \rho_{2}) &\implies \text{Eval}(f\ (\text{Eval}((4,6),\ \rho _{2})),\ \rho_{2}) \\
&\implies \text{Eval}(f\ (\text{Eval}((4,\text{Val } 6),\ \rho_{2})),\ \rho_{2}) \\
&\implies \text{Eval}(f\ (\text{Eval}((\text{Eval}(4,\ \rho_{2}),\text{Val }6),\ \rho_{2})),\ \rho_{2}) \\
&\implies \text{Eval}(f\ (\text{Eval}((\text{Val } 4, \text{Val }6),\ \rho_{2})), \rho_{2}) \\
&\implies \text{Eval}(f\ (\text{Val}\ (4,6)),\rho_{2}) \\
&\implies \text{Eval}(\text{Eval}(f,\ \rho_{2})\ (\text{Val}\ (4,6)),\ \rho_{2}) \\
&\implies \text{Eval}((\text{Val }\mathopen<(n,m)\to(g\ n,g\ m),\\
&\qquad\qquad\qquad\quad\{ g\to\mathopen<n+5,\ \{\}\to\mathclose>,\\
&\qquad\qquad\qquad\quad f\to\mathopen< n\to n+5,\{\}\mathclose> \}\mathclose>)\ (\text{Val}(4,6)),\  \rho_{2}) \\
&\implies \text{Eval}((g\ n,\ g\ m),\ \{ n\to 4, m\to 6, \\
&\qquad\qquad\qquad\quad g\to\mathopen<n\to n+5, \{  \} \mathclose>,\ f\to\mathopen<n\to n+5,\{  \} \mathclose> \}) \\
&\implies \text{Eval}((g\ n,\ g\ m),\ \rho') \\
&\implies \text{Eval}((g\ n,\ \text{Eval}(g\ m,\ \rho')),\ \rho') \\
&\implies \text{Eval}((g\ n,\ \text{Eval}(g\ (\text{Val } 6),\ \rho')),\ \rho') \\
&\implies \text{Eval}((g\ n,\ \text{Eval}((\text{Eval}(g,\ \rho'))(\text{Val }6),\ \rho')),\ \rho')
\end{align}
$$$$
\begin{align}
&\implies \text{Eval}((g\ n,\ \text{Eval}((\text{Val}\mathopen< n\to n+5, \{  \}\mathclose>)(\text{Val } 6),\ \rho')),\ \rho') \\
&\implies \text{Eval}((g\ n,\ \text{Eval}(n+5,\ \{ n\to 6 \}+\{  \})),\ \rho') \\
&\implies \text{Eval}((g\ n,\ \text{Eval}(n+5, \{ n\to_{6} \})),\ \rho') \\
&\implies \text{Eval}((g\ n,\ \text{Eval}(n+(\text{Val } 5),\ \{ n\to_{6} \})),\ \rho') \\
&\implies \text{Eval}((g\ n,\ \text{Eval}((\text{Eval}(n,\ \{ n\to 6 \}))+\text{Val } 5),\ \{ n\to 6 \}),\ \rho') \\
&\implies \text{Eval}((g\ n,\ \text{Eval}((\text{Val }6)+(\text{Val }5),\ \{ n\to 6 \})),\ \rho') \\
&\implies \text{Eval}((g\ n,\ \text{Val }11),\ \rho') \\
&\implies \text{Eval}((\text{Eval}(g\ n,\ \rho'),\ \text{Val }11),\ \rho') \\
&\implies \text{Eval}((\text{Eval}(g\ (\text{Eval}(n,\ \rho')),\ \rho'),\ \text{Val }11),\ \rho') \\
&\implies \text{Eval}((\text{Eval}(\text{Eval}(g,\ \rho')(\text{Val }4),\ \rho'),\text{Val 11}),\ \rho') \\
&\implies> \text{Eval}((\text{Eval}((\text{Val}\mathopen<n\to n\to n+5,\{\} \mathclose>)(\text{Val }4),\ \rho'),\ \text{Val }11),\ \rho') \\
&\implies \text{Eval}((\text{Eval}(n+5,\ \{ n\to 4 \}+\{  \}),\ \text{Val }11),\ \rho') \\
&\implies \text{Eval}((\text{Eval}(n+5,\ \{ n\to 4 \}),\ \text{Val }11),\ \rho') \\
&\implies \text{Eval}(((\text{Eval}(n+\text{Eval}(5,\ \{ n\to 4 \}),\ \{ n\to 4 \}),\ \{ n\to 4 \}), \text{Val }11),\ \rho') \\
&\implies \text{Eval}((\text{Eval}(n+(\text{Val }5),\{ n\to 4 \}),\ \text{Val }11),\ \rho') \\
&\implies \text{Eval}((\text{Eval}(\text{Eval}(n,\{ n\to 4 \})+(\text{Val }5),\{ n\to 4 \}),\ \text{Val }11),\ \rho')
\end{align}
$$
## Lists
Lists can take one of two forms:
- Empty list, written `[]`
- Non-empty list, written `x :: xs`
	- `x` is head element, `xs` is tail list, `::` called "cons"
- Syntactic sugar: `[x] == x :: []`
- `[x1; x2; ...; xn] == x1 :: x2 :: ... :: xn :: []`

```ocaml
let fib5 = [8;5;3;2;1;1];;
(* val fib5 : int list = [8; 5; 3; 2; 1; 1] *)
let fib6 = 13 :: fib5;;
(* val fib6 : int list = [13; 8; 5; 3; 2; 1; 1] *)
(8::5::3::2::1::1::[]) = fib5;;        (* compare lists *)
(* - : bool = true *)
fib5 @ fib6;;                          (* appending list *)
(* - : int list = [8; 5; 3; 2; 1; 1; 13; 8; 5; 3; 2; 1; 1] *)
```

Lists are _homogenous_, so you can't do  `[1; 3.2; 7]`.

### Functions Over Lists
```ocaml
let rec double_up list = match list with 
	| [] -> []
	| (x :: xs) -> (x :: x :: double_up xs);;
(* val double_up : 'a list -> 'a list = <fun> *)

let fib5_2 = double_up fib5;;
(* val fib5_2 : int list = [8; 8; 5; 5; 3; 3; 2; 2; 1; 1; 1; 1] *)
let silly = double_up ["hi"; "there"];;
(* val silly : string list = ["hi"; "hi"; "there"; "there"] *)

let rec poor_rev list = match list with
	| [] -> []
	| (x :: xs) -> poor_rev xs @ [x];;
(* val poor_rev : 'a list -> 'a list = <fun> *)
poor_rev silly;
(* - : string list = ["there"; "there"; "hi"; "hi"] *)
```

Functions on recursive datatypes like lists tend to be recursive. We typically use _structural recursion_.
- Recursive calls made to components of structure of the same recursive type
- Base cases of recursive types stop the recursion of the function

_Example_: How do we write code for the length of the list?
```ocaml
let rec length list = match list with
	| [] -> 0
	| (x :: xs) -> 1 + length xs;;
(* val length : 'a list -> int = <fun> *)
length [5; 4; 3; 2];;
(* - : int = 4 *)
```
Nil case `[]` is base case. Cons case recurses on component list `xs`.

_Example_: How can we efficiently answer if two lists have the same length?
```ocaml
let rec same_length list1 list2 = match list1 with
	| [] -> (match list2 with
			| [] -> true
			| (y :: ys) -> false)
	| (x :: xs) -> (match list2 with
			| [] -> false
			| (y :: ys) -> same_length xs ys)
```

_Example_: Write a function that takes a list of int and returns a list of the same length, where each element has been multiplied by 2
```ocaml
let rec doubleList list = match list with
	| [] -> []
	| (x :: xs) -> (2 * x) :: doubleList xs
```
## Higher-Order Functions Over Lists
```ocaml
let rec map f list = match list with
	| [] -> []
	| (h :: t) -> (f h) :: (map f t);;
(* val map : ('a -> 'b) -> 'a list -> 'b list = <fun> *)
map plus_two fib5;;
(* - : int list = [10; 7; 5; 4; 3; 3] *)
map (fun x -> x - 1) fib6;;
(* : int list = [12; 7; 4; 2; 1; 0; 0] *)
```

We can use the higher-order recursive map function instead of direct recursion
```ocaml
let doubleList list = List.map(fun x -> 2 * x) list;;
(* val doubleList : int list -> int list = <fun> *)
doubleList [2; 3; 4];;
(* - : int list = [4; 6; 8] *)
```
It's the same function, but no explicit recursion!