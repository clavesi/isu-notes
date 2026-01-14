---
tags:
  - Notes
  - STAT330
---
# Set Notation and Event Operations
If x is an element/outcome of set B, this is $x \in B$
If y is not in element of set B, this is $x \notin B$
If every element of set A is also an element of set B, then A is a subset of B. $A \subseteq B$
	- Or B is a superset of A. $A \supseteq B$
If A is a subset of B, but A is not equal to B (meaning there's an element in B not in A), then A is a proper/strict subset of B. $A \subset B$
	- There's also $A \subsetneq B$ which emphasizes that $A \neq B$ since some places don't use $\subset$ to indicate that.

A __union__ ($\cup$) of $A \cup B$ is the event consisting of all outcomes in A _or_ in B or in _both_.
- $A\cup B = {\omega \ | \  \omega \in A \ \text{or} \ \omega\in B}$
A __intersection__ ($\cap$) of $A \cap B$ is the event consisting of all outcomes simultaneously in A _and_ in B.
- $A \cap B = {\omega \ | \ \omega \in A \ \text{and} \ \omega \in B}$
The __complement__ ($\bar{A}$)  of an event A ($\bar{A}$) is the event consisting of all outcomes _not_ in A. 
- $\bar{A}={\omega \ | \ \omega \notin A}$
__De Morgan's Law__
- $(\overline{A \cup B}) = \bar{A}\cap\bar{B}$
- $(\overline{A \cap B}) = \bar{A}\cup\bar{B}$
The __empty set__ ($\emptyset$) is a set containing no elements, usually denoted by {}. The empty set is a subset of every set
- $\emptyset \subseteq A$
Sets A,B are __disjoint/mutually exclusive sets__ if their intersection is empty.
- $A\cap B = \emptyset$
Sets $A_{1},A_{2},A_{3},\dots$ are __pairwise disjoint sets__ if $A_{i} \cap A_{j} = \emptyset$ for any $i \neq j$

## Practice Problems
$\Omega = \{1, 2, 3, 4, 5\}$
$A = \{1, 2, 3\}$
$B = \{2, 3, 4\}$
$C = \{4, 5\}$

1. $\bar{A}=\{4,5\}$
2. $A \cup B = \{1, 2,3, 4\}$
3. $A \cap B = \{2, 3\}$
4. $A \cap C = \emptyset$
5. Are A and B disjoint? no
6. Are A and C disjoint? yes
7. Are A,B,C pairwise disjoint? no