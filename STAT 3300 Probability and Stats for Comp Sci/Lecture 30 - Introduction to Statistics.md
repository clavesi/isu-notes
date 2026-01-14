---
tags:
  - Notes
  - STAT330
---
# Introduction to Statistics
## Terminology
__Population__: All individuals (or items) of interest
- Typically we want to learn _something_ about the population
- Usually impossible to get information from entire population
__Sample__: A subset of the population
- Since samples are much smaller than population, it's possible to actually get information about the sample
- This information is called __data__ or __sample data__
__Statistics__: (as a field)
- Use probability to learn about the real world (population) from data (sample)
- Assuming random mechanism generated the data allows us to use probability

__Population "measurements"__
- $X_{1},X_{2},\dots,X_{n}\stackrel{iid}{\sim}f_{X}(x)$
- $X_{i}$ represents (theoretical) measurements from the population
- $f_{X}(x)$ represents the population distribution
__Observations__
- $x_{1},x_{2},\dots,x_{n}$ are the observed data (or realization of the random variables)
- $x_{i}$ are actual measurements from the sample
Use the observed values $(x_{1},\dots,x_{n})$ to learn about the population.
---
_Example_: A machine fills bottles of water. We are interested in the amount of water filled in the bottles.
- $X_{i}=$ amount of water filled in bottle $i$ for $i=1,\dots,n$
- $X_{i}$ follows _some_ distribution (with _some_ parameters)

So take a __sample__ of $n$ bottles from the machine and measure the amount of water in them.
- Gives observed values $x_{1},\dots,x_{n}=(500.01,\dots,499.80)$
- Use this information to understand how much water the machine fills in general (population)
---
Typically, we assume a __simple random sample (SRS)__ is drawn from the population to create our sample
- All subsets of same size are equally likely to be chosen
- Guarantees the sample is representative of population
	-> leads to good inferences
- If not, we will introduce __bias__ in our sample
	-> inferences can be way off from the truth
	-> leads to untrustworthy results
## Descriptive Statistics
Once we have obtained data from the sample, what comes next?

__Descriptive Statistics__: Describe/summarize key features of the data
- Graphics -> visualize the data, describe shape, etc
- Numbers -> numerical summaries of quantities of interest

No conclusions are made yet. We just want an idea of what the data looks like.
## Inferential Statistics
__Inferential Statistics__: Draw conclusions about the population/distribution that generate the data
1. __Estimation__: Estimate the parameters of the probability distribution that generated the data
	- In probability portion of the course, we assumed we knew the parameters of the distribution to answer questions.
		- Ex: Get average of 5 hits per hour to a website. $X=$ # of hits in next hour. $X\sim \text{Pois}(5)$. What is $\mathbb P(X<3)$?
	- In statistics, parameters are unknown and need to be estimated by the data
		- Confidence intervals
		- Hypothesis testing
2. __Prediction__: Estimate parameters of a data model, then use model to predict values for new observations

_Example_: $X=$ ACT score and $Y=$ Freshman GPA
We model relationship as between $X$ and $Y$ as
$$Y=f(X)+\epsilon$$
Use data to learn about the form of $f(X)$, "fit" a model, and then we can predict the GPA of a new student based on their ACT score.
$$\hat{Y}_{new}=\hat{f}(X)$$
