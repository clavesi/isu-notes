---
tags:
  - Notes
  - CS3420
---
# Basic OCaml and Env
## Basic OCaml
- Higher order applicative language
- Call-by-value parameter passing
- Modern syntax
- Parametric polymorphism (aka structural polymorphism)
- Automatic garbage collection
- User-defined algebraic data types
- This course only covers a small subset of OCaml

> [!example] Session in OCaml
> ```ocaml
> % ocaml
> Objective Caml version 4.07.1
> # (* Read-eval-print loop; expressions and declarations *)
>   2+3;; (* Expression *)
> - : int = 5
> # 3 < 2;;
> - : bool = false
> 
> # let x = 2 + 3;; (* declaration *)
> val x : int = 5
> # let test = 3 < 2;;
> val test : bool = false
> # let a = 1 let b = a + 4;; (* Sequence of decs *)
> val a : int = 1
> val b : int = 5
>
> # let plus_two n = n + 2;;
> val plus_two : int -> int = < fun>
> # plus_two 17;;
> - : int = 19
>```

There is no overloading for the basic arithmetic operations. You add to add a `.` to make it work for floats
```ocaml
# 15 * 2;;
- : int = 30
# 1.35 + 0.23;; (* Wrong type of addition *)
Characters 0-4:
 1.35 + 0.23;; (* Wrong type of addition *)
 ^^^^^^
Error: This expression has type float but an expression was expected of type
	int
# 1.35 +. 0.23;;
- : float = 1.58
```
There's thus also no implicit coercion
```ocaml
# 1.0 * 2;; (* No implicit coercion *)
Characters 0-3:
 1.0 * 2;; (* N implicit coercion*)
 ^^^^^
Error: This expression has type float but an expression was expected of type
	int
```

Booleans
```ocaml
# true;;
- : bool = true
# false;;
- : bool = false
# if b > a then 25 else 0;;
- : int = 25

# 3 > 1 && 4 > 6;;
- : bool = false
# 3 > 1 || 4 > 6;;
- : bool = true
# (print_string "Hi\n"; 3 > 1) || 4 > 6;;
Hi
- : bool = true
# 3 > 1 || (print_string "Bye\n"; 4 > 6);; (* Short-circuits to true after first case*)
- : bool = true
# not (4 > 6);;
- : bool - true
```

Sequencing Expressions
```ocaml
# "Hi there";; (* string type *)
- : string = "Hi there"
# print_string "Hello world\n";; (* unit type *)
- : unit = ()
# (print_string "Bye\n"; 25);; (* Sequence of expressions *)
Bye
- : int = 25
```

Recursive Functions
```ocaml
# let rec factorial n = if n = 0 then 1 else n * factorial (n-1);;
val factorial : int -> int = < fun>
# factorial 5;;
- : int = 120
# (* rec keyword is needed for recursive function *)
```
Full example: Compute $n^2$ recursively using $n^2=(2n-1)+(n-1)^2$
```ocaml
# let rec nthsq n =       (* rec for recursion *)
  match n                 (* pattern matching for cases *)
  with 0 -> 0             (* base case *)
  | n -> (2 * n - 1)      (* recursive case *)
	  + nthsq (n-1);;     (* recursive call*)
val nthsq : int -> int = < fun>
# nthsq 3;;
- : int = 9
```
The structure of recursion is similar to an inductive proof.
- Base case is the last case; it stops the computation
- Recursive call must be to arguments that are somehow _smaller_ so it can progress to the base case
- `if` or `match` must contain base case
- Failure of these may cause failure of termination
## Environments

__Environments__ record what value is associated with a given identifier. It's central to the semantics and implementation of a language. It's notation is
$$\rho=\{ \text{name}_{1}\to \text{value}_{1},\text{name}_{2}\to \text{value}_{2} \}$$
It uses set notation, but describes a partial function. It's often stored as a list or stack. To find a value, start from left and take first match.
```ocaml
# 2 + 3;; (* doesn't affect environment *)
# let test = 3 < 2;;
val test : bool = false
// p1 = {test->false}
# let a = 1 let b = a + 4;;
// p2 = {b->5, a->1, test->false}

# let test = 3.7;; (* new binding *)
// p3 = {b->5, a->1, test->3.7}

# let b = 5 * 4
// p4 = {b->20, test->3.7, a->1}
	in 2 * b;;
- : int = 40
// p5 = p3 = {test->3.7, a->1, b->5}
# b;;
- : int = 5

# let c = 
	let b = a + a
// p6 = {b->2} + p3
	  = {b->2, test->3.7, a->1}
	in b * b;;
val c : int = 4
// p7 = {c->4, test->3.7, a->1, b->5}
# b;;
- : int = 5
```


Values are fixed at declaration time
```ocaml
# let x = 12;;
val x : int = 12
# let plus_x y = y + x;;
val plus_x : int -> int = < fun>
# plus_x 3;;
- : int = 15

# let x = 7;; (* new declaration, not an update *)
val x : int = 7
# plus_x 3;;
- : int = 15 (* see, it's still 15 *)
```

Thus, we see functions are first-class values in OCaml. What value does the environment record for a function variable? A __closure__—a pair of an environment and an association of a formal parameter (the input variables) with an expression (the function body), written as
$$f\to<(v_{1},\dots,v_{n})\to \exp,\ \rho_{f}>$$
Where $\rho_{f}$ is the environment in effect when $f$ is defined (if $f$ is a simple function). We'll come back later to the "formal parameter".

When `plus_x` was defined, it had the environment
$$\rho_{\text{plus\_x}}=\{ \dots,x\to 12,\dots \}$$
Recall: `let plus_x y = y+x` is really `let plus_x = fun y -> y + x`.
The closure for $\text{fun }y\to y+x$:
$$<y\to y+x,\ \rho_{\text{plus\_x}}>$$
The environment just after `plus_x` defined:
$$\{ \text{plus\_x}\to<y\to y+x,\rho_{\text{plus\_x}}>+\rho_{\text{plus\_x}} \}$$