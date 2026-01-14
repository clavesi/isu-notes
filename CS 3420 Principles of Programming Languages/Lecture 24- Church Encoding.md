---
tags:
  - Notes
  - CS3420
---
# Church Encoding
We can represent natural numbers in a lot of ways.

| zero  | 0   | 영   | $\lambda fx.x$    |
| ----- | --- | --- | ----------------- |
| one   | 1   | 하나  | $\lambda fx.fx$   |
| two   | 2   | 둘   | $\lambda fx.ffx$  |
| three | 3   | 셋   | $\lambda fx.fffx$ |
Representing them using lambda calculus such that
- $\operatorname{nat}=\operatorname{Suc}\operatorname{nat}|\,0$
- $\overline{\operatorname{Suc}}=\lambda nfx.f(n\, f\, x)$
- $\overline{\operatorname{Suc}n}=\lambda fx.f(n\, f\, x)$
- $\overline{0}=\lambda fx.x$
is called __Church Numerals__.