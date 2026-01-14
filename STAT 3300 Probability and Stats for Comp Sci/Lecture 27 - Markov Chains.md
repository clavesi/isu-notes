---
tags:
  - Notes
  - STAT330
---
# Markov Chains
A stochastic process $X_{t}$ satisfies the __Markov property__ if for any $t_{1}<t_{2}<\dots <t_{n}<t$ and any sets $A; A_{1},\dots,A_{n}$
$$\mathbb P\{ X_{t}\in A \vert X_{t_{1}}\in A_{1},\dots,X_{t_{n}}\in A_{n} \}=\mathbb P\{ X_{t} \in A\vert X_{t_{n}}\in A_{n} \}$$
- The probability distribution of $X_{t}$ at time $t$ only depends on its previous state—similar to being memoryless, but not quite since it does give the current info.
- If the above is satisfied, then $X_t$ is called a __Markov Chain__

1. A (fair) coin is flipped over and over. If the coin lands on heads, you win $1. If it lands on tails, you lose $1. Let $X_{t}$ be your profit after $t$ flips.
	- $\mathbb P(X_{5}=3 | X_{4}=2)=\frac{1}{2}$
	- $\mathbb P(X_{5}=| X_{4}=2, X_{3}=1, X_{2}=2, X_{1}=1)=\frac{1}{2}$
	- Knowing more of the past outcomes doesn't change the fact of the next outcome
2. An urn contains 2 red balls and 1 green ball. A ball is drawn (without replacement) from the urn yesterday and today. Another ball will be drawn tomorrow. Suppose you drew a red ball yesterday and a red ball today.
	- $\mathbb P(\text{Red tomorrow}|\text{Red today})=\frac{1}{2}$
	- $\mathbb P(\text{Red tomorrow}|\text{Red today}, \text{Red yesterday})=0$
	- Since the two are not equivalent, this is not a Markov chain.
## Discrete-Time Discrete-State Markov Chain
Suppose we have a Markov chain with time set $\mathrm{T}=\{ 0,1,2,\dots \}$ and state space $\{ 0,1,2,\dots \}$. Two things we need to know about $X_{t}$:
1. Initial distribution ($P_{0}$): $P_{0}(x)=\mathbb P(X_{0}=x)$ usually given as a vector of probabilities for the initial states of $X_t$
	- Ex: State space = $\{ 0,1,2 \}$; $P_{0}=\{ 0.3,0.4,0.3 \}$
2. Transition probabilities:
	- _1-step_ transition probability: probability of moving from state $i$ to state $j$ in 1 step
$$p_{ij}=\mathbb P(X_{t+1}=j|X_{t}=i)$$
	- _h-step_ transition probability: probability of moving from state $i$ to state $j$ in $h$ steps
$$p_{ij}^{(h)}=\mathbb P(X_{t+h}=j | X_{t}=i)$$

We assume that the Markov Chain (MC) is _homogeneous_—i.e. transition probabilities $p_{ij}$ are independent of $t$.
- For all times $t_{1},t_{2}\in \mathrm{T},\ p_{ij}(t_{1})=p_{ij}(t_{2})$

Then the distribution of homogenous MC is completely determined by the initial distribution ($P_{o}$) and one step transition probability ($p_{ij}$)

_Main Idea_: Start with an initial distribution $P_{0}$. Then use the one-step transition probability $p_{ij}$ to "jump" forward to the next step. Then, we can keep going forward one step at a time.
$$
\begin{align}
&\{ X_{t} \}\\
P_{0}&=\begin{pmatrix}
0 & 1 & 2 \\
0.3 & 0.4 & 0.3 
\end{pmatrix}
\end{align}
$$
## Examples
_Example_: In the summer, each day in Ames is either sunny or rainy. A sunny day is followed by another sunny day with probability 0.7, whereas a rainy day is followed by a sunny day with probability 0.4. It rains on Monday. Make weather forecasts for Tuesday and Wednesday.
Let 1 = "Sunny" and 2 = "Rainy"
Let $\{ X_{t} \}=$ weather on day $t$, the sample space is $\{ 1,2 \}$
Initial distribution: $P_{0}=\begin{pmatrix}\stackrel{(1)}{0} & \stackrel{(2)}{1}\end{pmatrix}$
We have four transition probabilities:
	- If state 1 --> stay in state 1 or go to state 2
	- If state 2 --> stay in state 2 or go to state 1
$$
\begin{align}
P_{11} &= \mathbb P(X_{1}=1|X_{0}=1)=0.7 \\
P_{12} &= 1-P_{11}=0.3 \\
P_{21} &= \mathbb P(X_{1}=1|X_{0}=2)=0.4 \\
P_{22} &= 1 - P_{21} = 0.6
\end{align}
$$
Tuesday: 1 step transition
$$\mathbb P(T_{r} | M_{r})=P_{22}=\mathbb P(X_{1}=2|X_{0}=2)=0.6$$
Wednesday: 2 steps in future
$$
\begin{align}
\mathbb P(M_{r} \cap T_{r} \cap W_{r}) + \mathbb P(M_{r} \cap T_{s} \cap W_{r}) &= \mathbb P(W_{r}| M_{r} \cap T_{r})\mathbb P(M_{r}\cap T_{r})+ \mathbb P(W_{r}| M_{r} \cap T_{s})\mathbb P(M_{r}\cap T_{s}) \\
\text{recall: } \mathbb P(A|B)&= \frac{\mathbb P(A\cap B)}{\mathbb P(B)}\ \text{and we're given}\ \mathbb P(M_{s})=1\\
&= \mathbb P(W_{r}|T_{r}\cap M_{r})\mathbb P(T_{r}|M_{r})\mathbb P(M_{r})\\& \quad +\mathbb P(W_{r}|T_{s}\cap M_{r})\mathbb P(T_{s}|M_{r})\mathbb P(M_{r})\\
&= P_{22}\cdot P_{22}+P_{12}\cdot P_{21} \\
&= 0.6\cdot 0.6 + 0.3 \cdot 0.4 \\
&= 0.48
\end{align}
$$
## Step Transition Probability Matrix
For a homogeneous MC with state space $\{ 1,2,\dots n \}$, the 1-step transition probability matrix is
$$P = \begin{pmatrix}
p_{11} & p_{12} & \dots & p_{1n}  \\
p_{21} & p_{22} & \dots & p_{2n}  \\
\vdots & \vdots & \ddots & \vdots\\
p_{n1} & p_{n2} & \dots & p_{nn} 
\end{pmatrix}$$
The element from the $i$-th row and the $j$-th column is $p_{ij}$, which is the transition probability from state $i$ to state $j$

Similarly, one can define an $h$-step transition probability matrix
$$P = \begin{pmatrix}
p_{11}^{(h)} & p_{12}^{(h)} & \dots & p_{1n}^{(h)}  \\
p_{21}^{(h)} & p_{22}^{(h)} & \dots & p_{2n}^{(h)}  \\
\vdots & \vdots & \ddots & \vdots\\
p_{n1}^{(h)} & p_{n2}^{(h)} & \dots & p_{nn}^{(h)} 
\end{pmatrix}$$
Using the matrix notation, the following results follow:
- 2-step transition matrix $P^{(2)}=P \cdot P=P^2$
- h-step transition matrix $P^{(h)}=P^h=P \cdot P \cdot P \cdot \dots \cdot P$
- The initial distribution of $X_{0}$ is written as row vector $P_{0}$
- The distribution of $X_{h}$ (h-steps in the future) is $P_{h}=P_{0} P^h$
---
Back to the example above: We can solve the problem much more easily using transition matrices
$$
\begin{align}
P&=\begin{pmatrix}
0.7 & 0.3 \\
0.4 & 0.6
\end{pmatrix} \\
P^{(2)}&=P \cdot P= \begin{pmatrix}0.7 & 0.3 \\0.4 & 0.6\end{pmatrix} \cdot\begin{pmatrix}0.7 & 0.3 \\0.4 & 0.6\end{pmatrix}=\begin{pmatrix}
0.61 & 0.39 \\ 0.52 & 0.48
\end{pmatrix} \\
P^{(3)} &= P \cdot P \cdot P = \begin{pmatrix}0.61 & 0.39 \\ 0.52 & 0.48\end{pmatrix} \cdot\begin{pmatrix}0.7 & 0.3 \\0.4 & 0.6\end{pmatrix}  = \begin{pmatrix}
0.583 & 0.417 \\
0.556 & 0.444
\end{pmatrix}
\end{align}
$$
This is [[Matrix Multiplication|matrix multiplication]]. Remember! This is not just multiplying the terms by each other!

The distribution of $X$ h-steps in the future is $P_{h}=P_{0}\cdot P^h$

| $X_{0}$ | 1   | 2   |
| ------- | --- | --- |
| $P_{0}$ | 0   | 1   |

| $X_{1}$ | 1   | 2   |
| ------- | --- | --- |
| $P_{1}$ | 0.4 | 0.6 |

| $X_{2}$ | 1    | 2    |
| ------- | ---- | ---- |
| $P_{2}$ | 0.52 | 0.48 |
Notice how each row of the matrix sums to 1. This is not true for columns.

Tuesday:
$$P_{1}=P_{0}\cdot P=(0,1)\begin{pmatrix}
0.7 & 0.3 \\
0.4 & 0.3
\end{pmatrix}=(0.4, 0.6)=\text{60\% chance of rain}$$
Wednesday:
$$
P_{2}=P_{0}\cdot P^2 = (0,1)\begin{pmatrix}
0.61 & 0.39 \\
0.52 & 0.48
\end{pmatrix} = (0.52, 0.48)=\text{48\% chance of rain}
$$
Thursday:
$$P_{3}=P_{0}\cdot P^3=(0,1)\begin{pmatrix}
0.583 & 0.417 \\
0.556 & 0.444
\end{pmatrix}=(0.556, 0.444)=\text{44.4\% chance of rain}$$
___
_Example-ish_: Modeling the probability that a mosquito bites your face (split between Left, Center, and Right) each second $t=0,1,2,\dots$.
- If L, mosquito will stay with $p = 0.25$ or move to C with $p=0.75$
- If R, will stay with $p=0.25$ or move to C with $p=0.75$
- If C, it moves to L or R with $p=0.5$
$\{ X_{t} \}=$ pos of mosquito at time $t$
1 = L, 2 = C, 3 = R
$$
\begin{align}
P = 
\begin{pmatrix}
P_{11} & P_{12} & P_{13} \\
P_{21} & P_{22} & P_{23} \\
P_{31} & P_{32} & P_{33}
\end{pmatrix} &=
\begin{pmatrix}
0.25 &  0.75 & 0 \\
0.5 &  0 & 0.5 \\
0.25 &  0.75 & 0
\end{pmatrix} \\
P_{0} &= (0 , 1, 0) \\
P_{20} &= P_{0}P^{20} \\
&= P_{0}P^{20} \\
&= \begin{pmatrix}
0 & 1 & 0
\end{pmatrix}\begin{pmatrix}
\dots & \dots & \dots
\end{pmatrix}\\
\text{etc.}
\end{align}
$$
---
_Example-ish_:
- Offspring of a black lab is black with $p=0.6$ and brown with $p=0.4$
- Offspring of a brown lab is black with $p=0.2$ and brown with $p=0.8$
Say our dog Leo is a brown lab. What is the probability that his grand-dog (child's child) is black?
$\{ X_{t} \}=$ the color of the dog after $t$ generations
1 = brown, 2 = black
$$
\begin{align}
P_{0} &= (1,0) \\
P &= \begin{pmatrix}
0.8 & 0.2 \\
0.4 & 0.6
\end{pmatrix} \\
P_{11} &= \mathbb P(X_{t+1}=1| X_{t}=1) \\
P_{21} &= \mathbb P(X_{t+1}=1| X_{t}=2) \\
P_{2} &= P_{0}P^{(2)}=P_{0}P^2 \\
&= \begin{pmatrix}
1 & 0
\end{pmatrix}\begin{pmatrix}
0.8 & 0.2 \\
0.4 & 0.6
\end{pmatrix}\begin{pmatrix}
0.8 & 0.2 \\
0.4 & 0.6
\end{pmatrix} \\
&= \begin{pmatrix}
1 & 0
\end{pmatrix}\begin{pmatrix}
0.72 & 0.28 \\
0.56 & 0.44
\end{pmatrix}\\
&= \begin{pmatrix}
0.72 & 0.28
\end{pmatrix} \\
&= 0.28
\end{align}
$$

Jason wants to get a lab. He's partial to get a black lab with $p=0.7$ and brown lab with $p=0.3$. What is the probability that dog's kid is brown?
We don't have the initial state like above, but we do have his preference.
$$
\mathbb P_{\text{brown puppy}}=\begin{pmatrix}
0.3 & 0.7
\end{pmatrix}\begin{pmatrix}
0.8 & 0.2 \\
0.4 & 0.6
\end{pmatrix}=\begin{pmatrix}
0.52 & 0.48
\end{pmatrix}=0.52
$$
What about the grand-dog?
$$\mathbb P_{\text{brown grand-dog}}=\begin{pmatrix}
0.3 & 0.7
\end{pmatrix}\begin{pmatrix}
0.72 & 0.28 \\
0.56 & 0.44
\end{pmatrix}=$$