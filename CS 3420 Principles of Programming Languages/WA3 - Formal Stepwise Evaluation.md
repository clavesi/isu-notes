---
tags:
  - CS3420
---
# Formal Stepwise Evaluation
In the following, you will be given an OCaml expression to be evaluated and an environment in which the evaluation is to start. You are asked to give each step of evaluation, as described by the rules given in class for one-step evaluation of OCaml expressions. The rules are as follows:

|                 |                                                                                                            |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| EvalConst:      | Eval(const, env) => Val const                                                                              |
| EvalVar:        | Eval(var, env) => Val(env var) --- if var is in the domain of env                                          |
| EvalPair:       | Eval((Val v1, Val v2), env) => Val (v1,v2)                                                                 |
| EvalPairFst:    | Eval((exp1, Val v2), env) => Eval((Eval(exp1, env), Val v2), env)                                          |
| EvalPairSnd:    | Eval((exp1,exp2), env) => Eval((exp1, Eval(exp2, env)), env)                                               |
| EvalPrimOp:     | Eval((Val v1) op (Val v2), env) => Val (v1 op v2)                                                          |
| EvalPrimOpL:    | Eval(exp1 op (Val v2), env) => Eval((Eval(exp1, env) op (Val v2)), env)                                    |
| EvalPrimOpR:    | Eval(exp1 op exp2, env) => Eval(exp1 op (Eval(exp2, env)), env)                                            |
| EvalIfTrue:     | Eval(if Val true then exp_t else exp_f, env) => Eval(exp_t, env)                                           |
| EvalIfFalse:    | Eval(if Val false then exp_t else exp_f, env) => Eval(exp_f, env)                                          |
| EvalIf:         | Eval(if exp_b then exp_t else exp_f, env) =>  <br>    Eval(if Eval(exp_b, env) then exp_t else exp_f, env) |
| EvalApp:        | Eval ((Val < x -> exp_b, env_f>) (Val v), env) => Eval (exp_b, {x -> v} + env_f)                           |
| EvalAppFun:     | Eval (exp_f (Val va), env) => Eval (Eval(exp_f, env) (Val va), env)                                        |
| EvalAppArg:     | Eval(exp_f exp_a, env) => Eval(exp_f (Eval(exp_a, env)), env)                                              |
| EvalFun:        | Eval(fun x -> exp, env) => Val <x -> exp, env>                                                             |
| EvalLet:        | Eval(let x = Val v in exp2, env) => Eval(exp2, {x -> v} + env)                                             |
| EvalLetBinding: | Eval(let x = exp1 in exp2, env) => Evap(let x = Eval(exp1, env) in exp2, env)                              |
## Part 1
```
Eval(if x > 2 then 3 else x + 3, {x -> 1})
```

1. `Eval (if Eval (x > 2, {x -> 1}) then 3 else x + 3, {x -> 1}).`
2. `=> Eval (if Eval (x > (Eval (2, {x -> 1})), {x -> 1}) then 3 else x + 3, {x -> 1}).`
3. `=> Eval (if Eval (x > (Val 2), {x -> 1}) then 3 else x + 3, {x -> 1}).`
4. `=> Eval (if Eval ((Eval (x, {x -> 1})) > (Val 2), {x -> 1}) then 3 else x + 3, {x -> 1}).`
5. `=> Eval (if Eval ((Val 1) > (Val 2), {x -> 1}) then 3 else x + 3, {x -> 1}).`
6. `=> Eval (if Val false then 3 else x + 3, {x -> 1}).`
7. `=> Eval (x + 3, {x -> 1}).`
8. `=> Eval (x + (Eval (3, {x -> 1})), {x -> 1}).`
9. `=> Eval (x + (Val 3), {x -> 1}).`
10. `=> Eval ((Eval (x, {x -> 1})) + (Val 3), {x -> 1}).`
11. `=> Eval ((Val 1) + (Val 3), {x -> 1}).`
12. `=> Val 4`
## Part 2
```
Eval(let m = fun x -> fun y -> x * y in m y x, {x -> 3, y -> 5}))
```
1. `Eval (let m = Eval (fun x-> fun y-> x * y, {x -> 3, y -> 5}) in m y x, {x -> 3, y -> 5}).`
2. `=> Eval (let m = Val <x -> fun y-> x * y, {x -> 3, y -> 5}> in m y x, {x -> 3, y -> 5}).`
3. `=> Eval (m y x, {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
4. `=> Eval (m y (Eval (x, {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5})), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
5. `=> Eval (m y (Val 3), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
6. `=> Eval ((Eval (m y, {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5})) (Val 3), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
7. `=> Eval ((Eval (m (Eval (y, {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5})), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5})) (Val 3), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
8. `=> Eval ((Eval (m (Val 5), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5})) (Val 3), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
9. `=> Eval ((Eval ((Eval (m, {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5})) (Val 5), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5})) (Val 3), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
10. `=> Eval ((Eval ((Val <x -> fun y-> x * y, {x -> 3, y -> 5}>) (Val 5), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5})) (Val 3), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
11. `=> Eval ((Eval (fun y-> x * y, {x -> 5, y -> 5})) (Val 3), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
12. `=> Eval ((Val <y -> x * y, {x -> 5, y -> 5}>) (Val 3), {m -> <x -> fun y-> x * y, {x -> 3, y -> 5}>, x -> 3, y -> 5}).`
13. `=> Eval (x * y, {x -> 5, y -> 3}).`
14. `=> Eval (x * (Eval (y, {x -> 5, y -> 3})), {x -> 5, y -> 3}).`
15. `=> Eval (x * (Val 3), {x -> 5, y -> 3}).`
16. `=> Eval ((Eval (x, {x -> 5, y -> 3})) * (Val 3), {x -> 5, y -> 3}).`
17. `=> Eval ((Val 5) * (Val 3), {x -> 5, y -> 3}).`
18. `=> Val 15.`