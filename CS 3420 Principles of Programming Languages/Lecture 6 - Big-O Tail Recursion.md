---
tags:
  - Notes
  - CS3420
---
# Big-O
Expect most list operations to take _linear_ time $O(n)$
- Each step of the recursion can be done in constant time.
- Each step makes only one recursive call
List example: `multList`, `append`
Integer example: `factorial`

For _quadratic_ time: each step of the recursion takes time proportional to input. Each step of the recursion makes only one recursive call.
List example:
```ocaml
let rec poor_rev list = match list with [] -> []
	| (x::xs) -> poor_rev xs @ [x];;
(* val poor_rev : 'a list -> 'a list = <fun> *)
```

For _exponential_ running time: essentially the worst-case running time. Each step of recursion takers constant time and makes two recursive calls. It's easy to write naive code that is exponential for functions that _could_ be linear.
```ocaml
let rec slow n = 
	if n <= 1 then 1 
	else 1+slow (n-1) + slow(n-2)
(* val slow : int -> int = <fun> *)
List.map slow [1;2;3;4;5;6;7;8;9]
(* - : int list = [1; 3; 5; 9; 15; 25; 41; 67; 109] *)
```
# Tail Recursion
Tail position: A subexpression $s$ of expressions $e$, which is available and such that if evaluated, will be taken as the value of $e$
- `if (x>3) then x+2 else x-4`
	- `x+2` and `x-4` are in tail position
- `let x = 5 in x + 4`
	- `x+4` in tail position
Tail call: A function call that occurs in tail position
- `if (h x) then f x else (x + g x)`
	- `f x` and `(x + g x)` are tail calls

A recursive program is tail recursive if all recursive calls are tail calls. 
Tail recursive programs may be optimized to be implemented as loops, thus removing the function call overhead for the recursive calls.
Tail recursion generally requires extra "accumulator" arguments to pass partial results, and maybe an auxiliary function.

```ocaml
let rec rev_aux list revlist = match list with
	| [] -> revlist
	| x :: xs -> rev_aux xs (x::revlist);;
(* val rev_aux : 'a list -> 'a list -> 'a list = <fun>' *)
let rev list = rev_aux list [];;
(* val rev : 'a list -> 'a list = <fun> *)
```

_Example_:
```ocaml
let num_neg list =
	let rec num_neg_aux list curr_neg = 
		match list with
			| [] -> curr_neg
			| (x::xs) -> num_neg_aux xs
				(if x < 0 then 1 + curr_neg else curr_neg)
	in num_neg_aux list 0
```

An important optimization=: When a function call is made, the return address needs to be saved to the stack so we know where to return when the call is finished.
What if `f` calls `g` and `g` calls `h`h, but calling `h` is the last thing `g` does (a tail call)?
- Then `h` can return directly to `f` instead of `g`
# Recursion Neither Forward nor Tail 
```ocaml
let rec length_up list acc = match list with
	| [] -> acc
	| (x::xs) -> 1 + length_up xs (1 + acc)
```
# Folding
```ocaml
let rec fold_left f a list = match list with
	| [] -> a
	| (x::xs) -> fold_left f (f a x) xs;;
(*
val fold_left : ('a -> 'b -> 'a) -> 'a -> 'b list -> 'a = <fun>'
fold_left f a [x1;x2;...;xn] = f(...(f (f a x1) x2) ...)xn
*)
let rec fold_right f list b = match list with
	| [] -> b
	| (x::xs) -> f x (fold_right f xs b);;
(*
val fold_right : ('a -> 'b -> 'b) -> 'a list -> 'b -> 'b = <fun>
fold_right f [x1;x2;...;xn] b = f x1(f x2(...(f xn b)...))
*)
```

Folding forward recursion
```ocaml
let sumlist list = fold_right (+) list 0;;
(* val sumlist : int list -> int = <fun> *)
sumlist [2;3;4];;
(* - : int = 9 *)
let prodlist list = fold_right (*) list 1;;
(* val prodlist : int list -> int = <fun> *)
prodlist [2;3;4]
- : int = 24
```

Folding tail recursion
```ocaml
let rev list = fold_left
	(fun x -> fun | -> x :: |) (* comb op *)
	[] (* accumulator cell *)
	list
```

We can replace recursion by fold_right in any forward primitive recursive definition
- Primitive recursive means it only recurses on immediate subcomponents of recursive data structure
Can replace recursion by fold_left in any tail primitive recursive definition
---
_Example_: Find max
```ocaml
(* find_max : (int list -> bool) -> int list list -> int list * int = <fun> *)
let rec sum al = match al with
	| [] -> 0
	| b::bl -> b + sum bl

let rec find_max f l = match l with
	| [] -> ([], 0)
	| x::xs -> 
		if f x then
			(match find_max f xs with (maaxl, max) ->
				if sum x > max 
					then (x, sum x)
					else (maxl, max))
		else find_max f xs
```

Turn that find max to forward and tail recursion.

_Forward_
```ocaml
let rec find_max f l = match l with
	| [] -> ([], 0)
	| x::xs -> 
		let (maxl, max) = find_max f xs in
		if f x && sum x > max
			then (x, sum x)
			else (maxl, max)
```

_Tail_
```ocaml
let rec aux f l acc = match l with
	| [] -> acc
	| x::xs ->
		if f x && sum x > (snd acc)
			then aux f xs (x, sum x)
			else aux f xs acc
let find_max f l = aux f l ([], 0)
```

If the system stack size only allows 5 levels of stack, what happens when you execute the two versions on the following: `[[1;2;3];[10];[2;3;1]]`?

Imagine an evaluation happens at the list for the forward version:
- First stack
	- Pattern matching on `[[1;2;3];[10];[2;3;1]]` to be `[1;2;3]` and `[[10];[2;3;1]]`
	- Then run `sum x` as `sum [1;2;3`
	- So stack needs 1+3
	- Remember, sum is also forward!
- Second step of recursion, stack 2
	- Pattern matching on `[[10];[2;3;1]]` to be `[10]` and `[[2;3;1]]`
	- Then run `sum x` as `sum [10]`
	- So stack needs 2+1
- Imagine third step with stack 3
	- Pattern matching on `[[2;3;1]]` to be `[2;3;1]` and `[]`
	- Then run `sum x` as `sum [2;3;1]`
	- So stack needs 3+3 -> STACK OVERFLOW.

Imagine an evaluation happens at the list for the tail version:
- First stack
	- Pattern matching on `[[1;2;3];[10];[2;3;1]]` to be `[1;2;3]` and `[[10];[2;3;1]]`
	- Then run `sum x` as `sum [1;2;3`
	- So stack needs 2+3
	- Sum also turns to tail: 2+1
- Second step of recursion, stack 2
	- Pattern matching on `[[10];[2;3;1]]` to be `[10]` and `[[2;3;1]]`
	- Then run `sum x` as `sum [10]`
	- So stack needs 2+1
- Imagine third step with stack 3
	- Pattern matching on `[[2;3;1]]` to be `[2;3;1]` and `[]`
	- Then run `sum x` as `sum [2;3;1]`
	- So stack needs 2+1