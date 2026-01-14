---
tags:
  - CS311
---
# Recitation Problems
## Week 2
1. Prove by induction that
$$
\sum_{i=1}^{n}i^2=1^2+2^2+3^2+\dots+n^2=\frac{n(n+1)(2n+1)}{6}
$$
2. Assume $n$ is even. Compute the sum $\sum_{i=\frac{n}{2}}^{n}i$. You can use the sum $\sum_{i=1}^{n}i=\frac{n(n+1)}{2}$
3. Prove by contradiction that there is no largest integer.
4. Prove by contradiction that there is no largest prime number.
## Week  3
1. Prove that $2^{n+1}\in O(2^n)$
2. Prove or disprove $3^n\in O(2^n)$
3. Derive the worst case runtime of the following loop structures as a function of $n$ and determine its Big-O upper bound. You must show the derivation of all the steps till the end result. Assume atomic operations take unit time.
a. 
```
for (i=1l i<= nl i++) {
	for (j=1; i<= i; j++) {
		<atomic operation>
	}
}
```
b. 
```
for (i=n; i>1; i=i/2) {
	<atomic operation>
}
```
4. Prove that if $f_{1}(n)\in O(g_{1}(n))$ and $f_{2}(n)\in O(g_{2}(n))$, then
$$f_{1}(n)+f_{2}(n)\in O(g_{1}(n)+g_{2}(n))$$
## Week 4
1. Derive the worst case runtime of the following loop structure as a function of $n$ and determine its Big-O upper bound. you must show the derivation of the end result. Assume the runtime is expressed as follows:
$$\text{Runtime}=\sum_{i=1}^{n}\sum_{j=i}^{n}\sum_{k=i}^{j}\text{<atomic operation>}$$
2. You are given an array $A$ of integers, sorted in increasing order, and a target integer $T$. Write an algorithm to verify whether there exists two integers $x$ and $y$ in $A$ such that $x+y=T$. Discuss the derivation of the runtime of your algorithm.
	1. Example: $A=[3,6,9,10,11]$
		- $T=16\rightarrow \text{Yes}$
		- $T=14\rightarrow \text{Yes}$
		-  $T=11\rightarrow \text{No}$
		-  $T=22\rightarrow \text{No}$
## Week 5
1. Using a hash table of size 5 and a hash function $h(x)=(3x+2)\%5$ for positive integers, draw the result hash table array when the integers $1,7,4,6,9,13,3,2,5$ are added to the hash table in this order.
	a. Use a chaining hash table that is not enlarged when elements are added. When there is a collision, add the new element at the head of the linked list at an index.
	b. The load factor of a hash table $T$ is the ratio of number of elements stored to the number of slots in the table. Compute the load factor of this table after adding all the elements.
2. Given an array $A$ of integers, write an algorithm and its runtime to check if there are two elements whose sum is $K$. You must build a hash table $T$ in the process of developing your algorithm and give an expected or average runtime.
3. Given an array of distinct integers, write an algorithm using a hash table like in Problem 2 to check whether there are 4 distinct elements $x,y,z$ and $w$ such that $x+y=z+w$