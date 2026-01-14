---
tags:
  - Notes
  - STAT330
---
# Bayes' Rule
_Theorem_: (Bayes' Rule)
If $B_{1},\dots,B_{k}$ is a cover of partition of $\Omega$, and $A$ is an event, then
$$
\mathbb P(B_{j}\vert A)=\frac{\mathbb P(A\vert B_{j})\mathbb P(B_{j})}{\sum_{j=1}^{k}\mathbb P(A\vert B_{j})\mathbb P(B_{j})}
$$
Why?
$$
\mathbb P(B_{j}\vert A)=\frac{\mathbb P(A\cap B_{j})}{\mathbb P(A)}=\frac{\mathbb P(A\vert B_{j})\mathbb P(B_{j})}{\sum_{j=1}^{k}\mathbb P(A\vert B_{j})\mathbb P(B_{j})}
$$
(Definition of conditional probability in numerator, Law of Total Probability in denominator)
- Bayes' rule $\rightarrow$ way to "flip" conditional probabilities
- If we know $\mathbb P(A\vert B_{j})$ and $\mathbb P(B_{j})$, then we can obtain $\mathbb P(B_{j}\vert A)$
- Extremely useful!

_Example_: My email is divided into 3 folders: Normal, Important, and Spam. From past experience, the probability of emails belonging to these folders is 0.2, 0.1, and 0.7 respectively.
- Out of normal emails, the word "free" occurs with probability 0.01
- Out of important emails, "free" occurs with probability 0.01
- Out of spam email, "free" occurs with probability 0.9
My spam filter reads an email that contains the word "free". What is the probability that this email is actually spam?

Define events:
$N=$ email is normal, $I=$ email is important, $S=$ email is spam, $F=$ email contains "free", $\bar{F}=$email does not contain "free"
Given:
$\mathbb P(N)=0.2,\ \mathbb P(I)=0.1,\ \mathbb P(S)=0.7$
$\mathbb P(F\vert N)=0.01$
$\mathbb P(F\vert I)=0.01$
$\mathbb P(F \vert S)=0.9$
$\mathbb P(S\vert F)=\ ?$

$$
\begin{align}
\mathbb P(S\vert F) &= \frac{\mathbb P(S\cap F)}{\mathbb P(F)} \\
&= \frac{\mathbb P(S)\mathbb P(F\vert S)}{\mathbb P(S)\mathbb P(F\vert S)+\mathbb P(I)\mathbb P(F\vert I)+\mathbb P(N)\mathbb P(F\vert N)} \\
&= \frac{(0.7)(0.9)}{(.7)(.2)+(.1)(.01)+(.2)(.01)} \\
&= 0.995
\end{align}
$$
---
_Conceptually_
- Before knowing anything
	- probability that email is spam was $\mathbb P(S)=0.7$
- After knowing the email contains the word "free"
	- update probability based on this knowledge
	- probability of the email being spam is $\mathbb P(S\vert F)=0.995$
- We could calculate $\mathbb P(N\vert F)$ and $\mathbb P(I\vert F)$ also and classify the email to the category with the highest probability
	- In machine learning/statistics, this procedure is called a _naive Bayes classifier_

---
_Example_: Let $+$ denote the event the polygraph reading is positive (indication subject is lying). Let $T$ denote the event the subject is telling the truth and $L$ the event the subject is lying. According to polygraph studies (Gastwirth, 1987)
$$P(+ \vert L)=0.88$$
and hence $P(-\vert L)=0.12$. Also $P(-\vert T)=0.86$ and hence $P(+\vert T)=0.14$.
Personnel is screened and has no reason to lie, so that $P(T)=0.99$ whereas $P(L)=0.01$. What is the probability the person is telling the truth given that the polygraph is positive (subject is lying)?
$$
\begin{align}
 P(T\vert +) &= \frac{P(+\vert T)P(T)}{P(+\vert T)P(T)+P(+\vert L)P(L)} \\
&= \frac{0.14 \times 0.99}{0.14 \times 0.99 + 0.88 \times 0.01} \\
&= 0.94
\end{align}
$$
