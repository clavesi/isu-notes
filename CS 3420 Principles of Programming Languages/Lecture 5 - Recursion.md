---
tags:
  - Notes
  - CS3420
---
# Recursion
## Folding
Another common form "folds" an operation over the elements of the structure
```ocaml
let rec multList list = match list with
	| [] -> 1
	| x::xs -> x * multList xs;;
(* val mulList : int list -> int = <fun> *)
multList [2; 4; 6];;
(* - : int = 48 *)
```
Computes $(2\cdot(4\cdot (6 \cdot 1)))$
## Forward
In structural recursion, we split input into components and (eventually) recurse
__Forward recursion__ is a form of structural recursion. We first call the function recursively on all recursive components and then build final result from partial results. Wait until whole structure has been traversed to start building answer.
```ocaml
let rec double_up list = match list with
	| [] -> []
	| (x::xs) -> (x :: x :: double_up xs);;
(* val double_up : 'a list -> 'a list = <fun> *)

let rec poor_rev lit = match list with
	| [] -> []
	| (x::xs) -> let r = poor_rev xs in r @ [x];;
(* val poor_rev : 'a list -> 'a list = <fun> *)

let rec multList_fr list = match list with
	| [] -> 1
	| (x::xs) -> let r = (multList_fr xs) in (x * r)
```
## Recursing Over Lists
```ocaml
let rec fold_right f list b = match list with
	| [] -> b
	| (x::xs) -> f x (fold_right f xs b);;
(* val fold_right : ('a -> 'b -> 'b) -> 'a list -> 'b -> 'b = <fun>' *)
fold_right (fun s -> fun () -> print_string s) ["hi"; "there"] ();;
(* therehi- : unit = () *)
```