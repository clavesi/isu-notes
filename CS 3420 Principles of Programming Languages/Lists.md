---
tags:
  - Notes
  - CS3420
---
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