---
tags:
  - Notes
  - CS3420
---
# Recursion
```ocaml
(* rec is needed for recursive function declarations *)
# let rec factorial n = if n = 0 then 1 else n * factorial(n-1);;
(* val factorial : int -> int = <fun> *)

# factorial 5;;
(* - : int = 120 *)
```

Compute $n^2$ recursively using $n^2=(2n-1)+(n-1)^2$
```ocaml
let rec nthsq n =
match n                         (* pattern matching for cases *)
with 0 -> 0                     (* base case *)
| n -> (2*n - 1) + nthsq(n-1);; (* recursive case *)
```

The structure of recursion is similar to an inductive proof.
# Lists
List can take one of two forms
- Empty list, written `[]`
- Non-empty list, written `x::xs`
	- `x` is head element, `xs` is tail list, `::` called "cons"
Some syntactic sugar: `[x] == x::[]`
- `[x1; x2; ...; xn] == x1::x2::..::xn::[]`

```ocaml
let fib5 = [8;5;3;2;1;1];;
(* val fib5 : int list = [8; 5; 3; 2; 1; 1] *)

let fib6 = [13;8;5;3;2;1;1];;
(* val fib6 : int list = [13; 8; 5; 3; 2; 1; 1] *)

(8::5::3::2::1::1::[]) == fib5;;
(* - : bool = true *)

fib5 @ fib6;;
(* - : int list = [8; 5; 3; 2; 1; 1; 13; 8; 5; 3; 2; 1; 1] *)
```

Lists are homogenous—each element has to be the same type otherwise there's an error.
# Functions Over Lists
```ocaml
let rec double_up list = match list
	with [] -> []
	| (x::xs) -> (x::x::double_up xs);;
(* val double_up : 'a list -> 'a list = <fun>*)

let fib5_2 = double_up fib5;;
(* val fib5_2 : int list = [8; 8; 5; 5; 3; 3; 2; 2; 1; 1; 1; 1] *)

let silly = double_up["hi"; "there"];;
(* val silly : string list = ["hi"; "hi"; "there"; "there"] *)


let rec poor_rev list = match list
	with [] -> []
	| (x::xs) -> poor_rev xs @ [x];;
(* val poor_rev = 'a list -> 'a list = <fun> *)
poor_rev silly;;
(* - : string list = ["there"; "there"; "hi"; "hi"] *)
```
# Structural Recursion
Functions on recursive datatypes—like lists—tend to be recursive.
Recursion over recursive datatypes generally by structural recursion.
- Recursive calls made to components of structure of the same recursive type
- Base cases of recursive types stop the recursion of the function

_Example_: Get length of list
```ocaml
let rec length list = match list
	with [] -> 0 (* Nil case *)
	| a::bs -> 1 + length bs;; (* Cons case *)
(* val length : 'a list -> int = <fun> *)

length[5; 4; 3; 2];;
(* - : int = 4 *)
```
Nil case `[]` is base case
Cons case recurses on component list `bs`

_Example_: Tell if two lists have the same length
```ocaml
let rec same_length list1 list2 = match list1
	with [] ->
		(match list2 with [] -> true
		| (y::ys) -> false)
	| (x::xs) ->
		(match list2 with [] -> false)
		| (y::ys) -> same_length xs ys
```

_Example_: Given list of ints, return list with each element doubled
```ocaml
let rec doubleList list = match list
	with [] -> []
	| x::xs -> (2*x) :: doubleList xs
```

# Higher-Order Functions Over Lists
## Map
```ocaml
let rec map f list = match list
	with [] -> []
	| (h::t) -> (f h) :: (map f t);;
(* val map : ('a -> 'b) -> 'a list -> 'b list = <fun> *)

map plus_two fib5;;
(* - : int list = [10; 7; 5; 4; 3; 3] *)
map (fun x -> x-1) fib6;;
(* : int list [ 12; 7; 4; 2; 1; 0; 0] *)
```

We can also use the higher-order recursive map function instead of direct recursion
```ocaml
let doubleList list = List.map(fun x -> 2*x) list;;
```
This is the same function, but with no explicit recursion.
## Folding
Another common form "folds" an operation over the elements of the structure
```ocaml
let rec multList list = match list
	with [] -> 1
	| x::xs -> x * multiList xs;;
(* val multList : int list -> int = <fun> *)
multList [2;4;6];;
(* - : int = 48 *)
(* computes 2 * (4 * (6 * 1)))
```

Our list length from above is also folding recursion. What do these two have in common?
# Forward Recursion
- In structural recursion, split input into components and (eventually) recurse
- Forward recursion is a form of structural recursion
- First call the function recursively on al recursive components, and then build final result from partial results
- Wait until whole structure has been traversed to start building answer
```ocaml
let rec double_up list = match list
	with [] -> []
	| (x::xs) -> (x::x::double_up xs);;
(* val double_up : 'a list -> 'a list = <fun>*)

let rec poor_rev list = match list
	with [] -> []
	| (x::xs) -> let r = poor_rev xs in r @ [x];;
(* val poor_rev = 'a list -> 'a list = <fun> *)

let rec multList_fr list = match list
	with [] -> 1
	| (x::xs) -> let r = (multList_fr xs) in (x*r)
```