---
tags:
  - Notes
  - STAT330
---
# Regression
__Regression__ is a method for learning the relationship between a response variable $Y$ and a predictor variable $X$. The relationship is summarized through the regression function $r(x)=\mathbb E(Y|X=x)$.

1. Learn the regression function, $r(x)$, from the data $(X_{1},Y_{1}),(X_{2}, Y_{2})\dots,(X_{n}, Y_{n})$
2. Explain the relationship between $X$ and $Y$
3. Use your learned regression function to predict the value $Y$ given $X=x$

After gathering the data, we can first look at scatterplots to decide the form of r(x)
![[regressionscatterplot.png]]
We could also use multiple predictors ($x$'s) in the regression function. This is called __multiple linear regression__
$$r(x)-\beta_{0}+\beta_{1}x_{1}+\beta_{2}x_{2}+\dots+\beta_{p}x_{p}$$
We will focus on __simple linear regression__ where the regression function has a linear form and uses a single predictor variable ($x$).

For $i=1,\dots,$ let
- $Y_{i}$ be the response for unit $i$ and
- $x_{i}$ be the predictor variable for unit $i$
The simple linear regression model assumes
$$Y_{i}|X_{i}=x_{i}\sim N(\beta_{0}+\beta_{1}x_{1}, \sigma^2)$$
and thus conditional on the model parameters ($\beta_{0},\beta_{1},\sigma^2$)
$$
\begin{align}
\mathbb E(Y_{i}|X_{i}=x_{i}) &= \beta_{0}+\beta_{1}x_{1} \\
\text{Var}(Y_{i}|X_{i}=x_{i}) &= \sigma^2
\end{align}
$$
The expectation is a line with y-intercept $\beta_{0}$ and slope $\beta_{1}$ and the variability around the line is given by $\sigma^2$

_Example_: Let
- $Y_{i}$ be the (average) FPS for card $i$ and
- $x_{i}$ be the clock speed in MHz for card $i$
A simple linear regression of FPS on clock speed assumes
$$Y_{i}|X_{i}=x_{i}\sim N(\beta_{0}+\beta_{1}x_{1}, \sigma^2)$$
Thus the expected FPS at a clock speed of $x$ MHz is
$$\mathbb E(Y|X=x)=\beta_{0}+\beta_{1}x$$
At a given $x$, there is a population of $Y$'s that are normally distributed with mean $\beta_{0}+\beta_{1}x$ and variance $\sigma^2$
![[regressionillustration.png]]

## Least Squares Regression
In practice, we have a sample from the model and use the data to estimate the regression function

For a given value $x_{i}$, we have
$y_{i}=$ observed values from the sample data
$\hat{y}_{i}=$ predicted/fitted values ($\hat{y}=\hat{\beta}_{0}+\hat{\beta}_{1}x_{1}$)

Define the residual as $\hat{\epsilon}_{1}=y_{i}-\hat{y}_{i}$ (this is a measure of how much your predicted value deviates from your observed value)

Ideally, we want residuals to be small. Method of __least squares__ finds $\hat{\beta}_{0}$ and $\hat{\beta}_{1}$ that minimizes the residual sum of squares (i.e., minimize $\sum_{i=1}^{n}(y_{i}-\hat{y}_{i})^2$)
![[regressionepsilon.png]]

Finding the line to minimize the residual sum of squares is a calculus problem. Given our data $(x_{1},y_{1}),\dots,(x_{n},y_{n})$, the least squares estimates $\hat{\beta}_{0}$ and $\hat{\beta}_{1}$ are
$$
\begin{align}
\hat{\beta}_{1} &= \frac{\sum_{i=1}^{n}(x_{i}-\bar{x})(y_{i}-\bar{y})}{\sum_{i=1}^{n}(x_{i}-\bar{x})^2}\\
\hat{\beta}_{0} &= \bar{y}-\hat{\beta}_{1}\hat{x}
\end{align}
$$
This yields the least squares regression line
$$\hat{y}=\hat{\beta}_{0}+\hat{\beta}_{1}x$$
---
_Example_:
For 6 fixed $x$, we simulated 6 $Y$ values from the model $Y=10+5x+\epsilon$ where $\epsilon\sim N(0,1.5^2)$

| x    | y     |
| ---- | ----- |
| 0.66 | 14.36 |
| 4.36 | 34.34 |
| 2.88 | 25.54 |
| 4.85 | 34.08 |
| 4.42 | 29.68 |
| 1.96 | 20.54 |
Find the least squares regression line.
$$
\begin{align}
\bar{x}=\frac{\sum x_{i}}{6}=3.188, &\qquad \bar{y}=\frac{\sum y_{i}}{6}=26.09,\\
\sum_{i=1}^{n}(x_{i}-\bar{x})^2=13.65, &\qquad \sum_{i=1}^{n}(x_{i}-\bar{x})(y_{i}-\bar{y})=64.626
\end{align}
$$
Then, we can plug in the above into $\hat{\beta}_{0}$ and $\hat{\beta}_{1}$ yielding the fitted equation:
$$
\begin{align}
\hat{\beta}_{1} &= \frac{\sum_{i=1}^{n}(x_{i}-\bar{x})(y_{i}-\bar{y})}{\sum_{i=1}^{n}(x_{i}-\bar{x})^2} = \frac{64.626}{13.65}=4.73 \\
\hat{\beta}_{0} &= \bar{y}-\hat{\beta}_{1}\bar{x}=26.09-(4.37)(3.188)=11.01
\end{align}
$$
So, our fitted least squares regression equation is
$$
\hat{y}=11.01 + 4.73x
$$
---
### Applications for Regression
How can we use the regression line?
1. Explain the relationship between $X$ and $Y$
	- $\hat{\beta}_{1}$ (slope) tells us the expected change in $Y$ for a unit increase in $X$
	- $\hat{\beta}_{0}$ (intercept) tells us the expected value of $Y$ when $X$ is 0
	We can also make confidence intervals and conduct hypothesis tests for $\hat{\beta}_{1}$
	- $H_{0}: \beta_{1}=0$ vs $H_{A}: \beta_{1}\neq 0$ (or, $<,>$)
	- Tests whether the slope is different than 0
	- If we find that slope is significantly different than 0, this indicates that using $X$ as a predictor is better than using a constant (flat) line to predict $Y$
2. Make predictions
	- Plug in values of $x$ into our fitted least squares regression line to predict $Y$
	- $\hat{y}=\hat{\beta}_{0}+\hat{\beta}_{1}x$

_Example_: Suppose a university wants to predict the Freshman GPA of applicants based on their ACT score. From past data, they fit a least squares regression line $\hat{Y}=0.796+0.094x$ where $x=$ACT score and $\hat{y}=$ predicted GPA. Predict GPA's for 2 applicants that have ACT scores of 32 and 27.
$\hat{Y}_{1}=0.796+0.094(32)=3.804$
$\hat{Y}_{2}=0.796+0.094(27)=3.334$
## Testing the Model
How good are our predictions? A common measure is the root mean square error (RMSE), which is a (biased) estimator of $\sigma$
$$\text{RMSE}=\sqrt{ \frac{1}{n}\sum_{i=1}^{n}(y_{i}-\hat{y}_{i})^2 }$$
- Observations: $y_{1},\dots,y_{n}$ (from data)
- Predictions: $\hat{y}_{1},\dots,\hat{y}_{n}$ (from data plugging in $x$'s into regression)
- Lower RMSE is better
However, this is not the best approach because the least squares regression line was constructed to minimize $\sum(y_{i}-\hat{y})^2$

Instead, we can test our predictions on a "test set", a set of data not used to build our prediction equation.
Split the data into 2 subsets: training data and test data. Build a model using training data and test how good it is on the test data.
1. Prepare the data
	- Start with full sample data: $(x_{1},y_{1}),\dots,(x_{n},y_{n})$
	- Split the sample data into two disjoint subsets: training data and test data
2. Obtain a model (regression line) using training data
	- Using the training data, fit a least squares regression line (model): $\hat{y}=\hat{\beta}_{0}+\hat{\beta}_{1}x$
3. Test the model using the test data
	- Observations: $y_{1},\dots,y_{n}$ (from data)
	- Predictions: $\hat{y}_{1},\dots,\hat{y}_{n}$ (from data plugging in $x$'s into regression)
	- Lower RMSE is better
If our model has a small RMSE, this indicates a good model. We can also compare different models by comparing their RMSEs.