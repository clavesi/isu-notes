---
tags:
  - Notes
  - STAT330
---
# Conditional Probability
## Contingency Table
A __contingency table__ gives the  distribution of 2 variables.

_Example_: Suppose in a small college of 1000 students, 650 students own iPhones, 400 own MacBooks, and 300 own both.
Defines $I$=owns iPhones and $M$=owns MacBook ^787b06

| PHONE\COMPUTER | $M$   | $\bar{M}$ | TOTAL |
| -------------- | ----- | --------- | ----- |
| $I$            | 300   | _350_     | 650   |
| $\bar{I}$      | _100_ | _250_     | _350_ |
| TOTAL          | 400   | _600_     | 1000  |
## Marginal Probability
The __marginal probability__ is the probability of a variable. It can be obtained from the margins of contingency table.

| PHONE\COMPUTER | $M$     | $\bar{M}$ | TOTAL    |
| -------------- | ------- | --------- | -------- |
| $I$            | 300     | 350       | **650**  |
| $\bar{I}$      | 100     | 250       | **350**  |
| TOTAL          | **400** | **600**   | **1000** |
What is the probability of owning a Mac? (i.e. marginal probability of owning a Mac)
$\mathbb P(M)=\frac{400}{1000}=0.40$
## Conditional Probability
Does knowing someone owns an iPhone change the probability they own a Mac?
Informally, a conditional probability is updating the probability of an event given information about another event.
If we know that someone owns an iPhone, then we can narrow our sample space to just the "owns iPhone" case.

| PHONE\COMPUTER | $M$     | $\bar{M}$ | TOTAL   |
| -------------- | ------- | --------- | ------- |
| $I$            | **300** | **350**   | **650** |
| $\bar{I}$      | 100     | 250       | 350     |
| TOTAL          | 400     | 600       | 1000    |
$\mathbb P(M\vert I)=\frac{300}{650}=0.46$

The __conditional probability__ of event A given event B provided $\mathbb P(B)\ne 0$ is
$$
\mathbb P(A\vert B)=\frac{\mathbb P(A\cap B)}{\mathbb P(B)}
$$
It can be obtained from the _rows/columns_ of contingency table.

Back to the _Example_: What is the probability of owning a Mac _given_ ($\vert$) they own an iPhone.
$$
\mathbb P(M\vert I)=\frac{\mathbb P(I \cap M)}{\mathbb P(I)}=\frac{0.3}{0.65}=0.46
$$
### Consequences of Conditional Probability
The definition of conditional probability gives useful results:
1. $$\mathbb P(A\vert B)=\frac{\mathbb P(A\cap B)}{\mathbb P(B)}\rightarrow\mathbb P(A\cap B)=\mathbb P(B)\mathbb P(A\vert B)$$
2. $$\mathbb P(B\vert A)=\frac{\mathbb P(A\cap B)}{\mathbb P(A)}\rightarrow \mathbb P(A\cap B)=\mathbb P(A)\mathbb P(B\vert A)$$
This gives us two additional ways to calculate the probability of intersections. Put it together:
$$
\begin{align}
\mathbb P(A\cap B)&=\mathbb P(B)\mathbb P(A\vert B)=\mathbb P(A)\mathbb P(B\vert A)\\
\mathbb P(A \vert B)&=\frac{\mathbb P(A)\mathbb P(B \vert A)}{\mathbb P(B)}
\end{align}$$

_Example_: Probability of pulling an ace and a king after 2 draws from a deck of cards.
$$
\begin{align}
\mathbb P(A\cap K)&=\mathbb P(A_{1}\cap K_{2})+\mathbb P(K_{1}\cap A_{2}) \\
&=\mathbb P(A_{1})\mathbb P(K_{2}\vert A_{1})+\mathbb P(K_{1})\mathbb P(A_{2} \vert K_{1})\\ 
&=\frac{4}{52}\cdot\frac{4}{51}+\frac{4}{51}\cdot\frac{4}{52}\\
&=0.012
\end{align}
$$
## Probability Calculations
A contingency table can also be written with probabilities instead of counts. This is called the _probability table_.
_Inner cells_ give "joint probabilities" $\longrightarrow$ probability of intersections
- $\mathbb P(A\cap B),\ \mathbb P(\bar{A}\cap B),\ etc.$
__Margins__ give "marginal probabilities" $\longrightarrow$ probability of variables
- $\mathbb P(A),\ \mathbb P(B),\ etc.$

| PHONE\COMPUTER | $M$      | $\bar{M}$ | TOTAL    |
| -------------- | -------- | --------- | -------- |
| $I$            | _0.30_   | _0.35_    | __0.65__ |
| $\bar{I}$      | _0.10_   | _0.25_    | __0.35__ |
| TOTAL          | __0.40__ | __0.60__  | __1__    |
$$
\begin{align}
\mathbb P(\bar{I})&=0.35\\
\mathbb P(M)&=0.40\\
\mathbb P(\bar{I}\cap M)&=0.1\\
\mathbb P(M \vert \bar{I})&=\frac{0.10}{0.35}=0.286\\ \\
\mathbb P(\bar{I}\vert M)&=\frac{0.10}{0.40}=0.25
\end{align}
$$
