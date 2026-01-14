---
tags:
  - Notes
  - STAT330
---
# Stochastic Process Introduction
A __stochastic process__ is a random variable that also depends on time. It is written as
$$X_{t}(\omega)=X(t,\omega)\ \text{for}\ t \in \mathrm{T}, \omega \in \Omega$$
where $\mathrm{T}$ is a set of possible times. e..g. $[0, \infty), \{ 0,1,2,\dots \}$ and $\Omega$ is the sample space of the experiment.
- $X_{t}(\omega)=X_{t}$ is the random variable
- The _time space_ is the collection of times in which $X_{t}$ "transitions"
- The _state space_ is the collection of values the RV $X_t$ can take on $\cup_{t\in \mathrm{T}}\mathrm{Im}(X_{t})$

Types of Stochastic Processes: $X_{t}$ can be
- Continuous-time, Continuous-state
- Discrete-time, Continuous-state
- Discrete-time, Discrete-state
- Continuous-time, Discrete-state

_Examples_:
1. Keep betting $5 on black in roulette, let $X_{t}$ be your profit after $t$ spins.
	- The time $t \in \mathrm{T}$ where $\mathrm{T}=\{ 1,2,3,\dots \}$
	- State space = $\{ \dots,-10,-5,0,5,10,\dots \}$
	- This is an example of a _discrete time_ and _discrete state_ stochastic process
2. Let $X_{t}$ be the number of customers in a store at time $t$.
	- The time $t \in \mathrm{T}$ where $\mathrm{T}=(0,\infty)$
	- State space = $\{ 0,1,2,3,\dots \}$
	- This is an example of a _continuous time_ and _discrete state_ stochastic process