---
tags:
  - Notes
  - CS3630
---
# Relational Algebra
What kind of operators do we want for a table?
- Create a table
- Drop a table
- Alter a table
- Insert a record
- Delete a record
- Search a record
- Update a rector
- Join two tables

A _user query_ is expressed using SQL or other languages, ideally natural languages. 
A query optimizer
- Enumerates the possible plans to evaluate expression
- Select a small subset of these plans and estimate their cost
![[queryoptimizer.png]]
A _parsed query_ is essentially treated as a __relational algebra__ expression with a set of basic operators whose operands are tables/relations.
- Selection ($\sigma$)
	The select operator ($\sigma_{c}(r)$) selects those tuples of $r$ that satisfy condition $c$
	- $A \leq B$
	- $A > B \land A < B$
	$\sigma_{c}(r)=\{ x:x\in r \land x \text{ satisfies condition } c \}$
	![[selectoperator.png]]
- Join ($\bowtie$)
	$r \bowtie s$ combines tuples of $r$ and $s$ agreeing on common attributes and is always defined.
	Suppose schema of $r$ is $R$ and schema of $s$ is $S$, then schema of $r \bowtie s$ is $R \cup S$.
	$r \bowtie s=\{ x: x[R]\in r \land x[S] \in s \}$ - for a tuple to be in $r \bowtie s$, its $R$ portion should be in $r$ and $S$ portion in $s$. Implicitly, $R$ and $S$ portions match on the common attributes $R \cap S$.
	![[joinoperator.png]]
- Project ($\Pi$)
	$\Pi_{X}(r)$ contains only $X$ columns and $X$ must consist of some attributes of $r$. 
	The schema of $\Pi_{X}(r)$ is $X$.
	$\Pi_{X}(r)=\{ x[X]:x\in r \}$ - here $x[X]$ includes only attributes in $X$ with other attributes excluded.
	![[projectoperator.png]]
	$\Pi_{AC}(r)$ is a set from which a "duplicate tuple was removed"
- Union, intersection, and difference,
	If $r$ and $s$ have the same schema
	- Union $r\cup s = \{ x:x \in r \lor x \in s \}$; all elements from both $r$ and $s$ with no duplicates
	- Intersection $r \cap s = \{ x: x \in r \land x \in s \}$; only elements common to both $r$ and $s$
	- Difference $r - s=\{ x: x \in r \land x \not\in s \}$; only elements that are in $r$ but not in $s$
	![[unionintersectiondifferenceoperator.png]]
- Renaming
	Sometimes it becomes necessary to rename attributes or relations before or after an operator is applied. This does not alter the information content!
	We use the syntactic form $\alpha \rightarrow \beta$ to express that the identifier $\alpha$ is changed to $\beta$.
	Consider $r \cup (s:C\rightarrow B):\rightarrow q$. Here, attribute $C$ in $s$ is renamed to $B$. After computing the union, the result is named as $q$. Note that "$:$" has the lowest priority.
	![[renamingoperator.png]]
- Cross product
	$r \times s$ concatenates tuples of $r$ and $s$ with every common attribute in $r$ and $s$ being renamed.
	In renaming, prefix "$r.$" and "$s.$" are used to make attributes unique across $r$ and $s$.
	$r \times s=\{ x \circ y: x \in \text{renamed }r \land y \in \text{renamed } y  \}$ where $\circ$ denotes concatenation of two tuples to form a larger tuple. The schema of $r \times s$ consists of all attributes of $r$ and $s$ after renaming.
	![[crossproductoperator.png]]
- Additional Join Operators
	$r \bowtie_{c} s=\{ x \circ y : x \in \text{renamed } r \land y \in \text{renamed }s \land x\circ y \text{ satisfies } c\}$ where the schema of $r \bowtie_{c} s$ consists of all attributes of $r$ and $s$ after renaming
	![[additionaljoinoperator.png]]

## Relational Algebra as a Query Language
`Emp` Table

| Name | DName | Salary |
| ---- | ----- | ------ |
| John | Toys  | 50k    |
| Mary | Toys  | 60k    |
| Lou  | Shoes | 55k    |
|      |       |        |
`Dept` Table

| DName | MName |
| ----- | ----- |
| Toys  | Mary  |

_Give the names and salaries of employees in Toys or Credit_
$$\Pi_{\text{Name, Salary}}(\sigma_{\text{DName}=\text{Toys}\ \lor \ \text{DName}=\text{Credit}}(\text{Emp}))$$

| Name | Salary |
| ---- | ------ |
| John | 50k    |
| Mary | 60k    |
Another algebraic expression for this query is
$$\Pi_{\text{Name, Salary}}(\sigma_{\text{DName}=\text{Toys}}(\text{Emp})) \cup \Pi_{\text{Name, Salary}}(\sigma_{\text{DName}=\text{Credit}}(\text{Emp}))$$
Different users may express the query in different ways

_Who is John's manager?_
$$\Pi_{\text{MName}}(\sigma_{\text{emp.DName}=\text{Dept.DName}\land \text{Name}=\text{John}}(\text{Emp}\times \text{Dept}))$$
Observe how operators are composed. This retrieves the following relation

| MName |
| ----- |
| Mary  |
## Exercises
_Given_
Sailors(<u>sid</u>, sname, rating, age)
Boats(<u>bid</u>, bname, color)
Reserve(<u>sid, bid, day</u>)
_Find_
- The names of sailors who have reserved boat 103
- The names of sailors who have reserved a red boat
- The colors of boats reserved by sailor Lubber
- The names of sailors who have reserved a red or a green boat
- The names of sailors who have reserved at least one boat
- The sid of sailors with age over 20 who have not reserved a red boat