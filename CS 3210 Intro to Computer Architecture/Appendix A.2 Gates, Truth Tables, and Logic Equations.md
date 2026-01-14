---
tags:
  - CS321
  - Notes
---

[[Appendix A.3 Combinational Logic| Next Section]] 
# Appendix A.2
Remember the computers are digital and use binary. Thus, signals  are (logically) true, or 1, or **asserted**; or they are (logically) false, 0, or **deasserted**.

Logic blocks are categorized as containing memory or not. Those without are *combinational* (this section and the next) and those with are *state*/*sequential* (seen in A.8).

## Truth Tables
Because a combinational logic block has no memory, it can be completely specified by defining the outputs for every possible set of inputs. For a logic block with $n$ inputs, there are $2^n$ entries in the truth table.

## Boolean Algebra
Another approach is to express the logic function with logic equations using *Boolean algebra*. In Boolean algebra, all variables are 0 or 1 and, in typical formulations, there are three operators:
- OR, written as $+$ or $\lor$, as in $A+B$ or $A\lor B$. The result of an OR operator is 1 if either of the variables is 1. The OR operation is also called a logical sum.
- AND, written as $\cdot$ or $\land$ , as in $A \cdot B$ or $A \land B$. The result of an AND operator is 1 only if both inputs are 1. The AND operation is also called a logical product.
- NOT, written as $\overline{A}$ or $\lnot$, as in $\lnot A$. The result of a NOT operator is 1 only if the input is 0. Applying the NOT operator results in the inversion/negation of the value.

There are several laws of Boolean algebra that are helpful in manipulating logic equations
- Identity law: $A\lor0=A$ and $A \land 1$ = A
- Zero and One laws: $A\lor 1 = 1$ and  $A \land 0 = 0$
- Inverse laws: $A \lor \overline{A} = 1$ and $A \land \overline{A} = 0$
- Commutative laws: $A \lor B=B \lor A$ and $A \land B = B \land A$
- Associative laws: $A \lor (B \lor C) = (A \lor B)\lor C$ and $A \land (B \land C) = (A \land B) \land C$
- Distributive laws: $A \land (B \lor C) = (A \land B) \lor (A \land C)$ and $A \lor (B \cdot C) = (A \lor B) \cdot (A \lor C)$

In addition, there are two other useful theorems, called DeMorgan's laws ^667ecd
- $\lnot(A \lor B) = \lnot A \land \lnot B$
- $\lnot (A \land B) = \lnot A \lor \lnot B$
## Gates
Logical blocks are built from **gates** that implement basic logic functions. For example, an AND gate implements the AND function.
Rather than draw inverters explicitly, a common practice is to add a "bubble" to the inputs or outputs of a gate to invert it.
Any logical function can be constructed using AND gates, OR gates, and inversion.
![[Gates.png]] ^b73261