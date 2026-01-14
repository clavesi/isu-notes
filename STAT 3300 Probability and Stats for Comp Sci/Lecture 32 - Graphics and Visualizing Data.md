---
tags:
  - Notes
  - STAT330
---
# Graphics and Visualizing Data
## Graphics
Besides reporting numerical summaries to describe data, we can also provide graphical descriptions. Some very common visualizations for _numerical_ data are:
1. Histograms
2. Boxplots
3. Scatterplots
### Histograms
This is the most common visualization for one numerical variable. It can be used to identify potential outliers and anomalies by looking for major "gaps" in the histogram.

To construct:
1. Start with a data set $x_{1},\dots,x_{n}$
2. Divide the data into $m$ intervals (usually of the same width) called "bins": $B_{1},\dots,B_{n}$
3. Count how many $x$'s fall into each bin
4. Draw bars up to the above counts for each bin interval
![[histogram_smoothing.png|500]]
- In the descriptive setting, histograms help us understand where the data falls.
- In the inferential setting, histograms can help us learn about the shape of the probability distribution that generated the data.

To understand the shape of the probability distribution, it's useful to use __scaled/probability histograms__
- Total area under histogram = 1
- Obtained by scaling the height of the histogram.
The area of the $i^{th}$ Bin ($B_{i}$) is
$$
\begin{align}
\text{Area}_{i} &= \text{height} \cdot \text{width of } B_{i} \\
\text{Area}_{i} &= \frac{\text{\# of }x\text{'s in }B_{i}}{n}
\end{align}
$$
Then, the height of $B_{i}$ is
$$\text{height}=\frac{\text{\# of x's in }B_{i}}{n\cdot\text{width of }B_{i}}$$
This height gives an estimate of probability of your $x$ being in the particular bin.
### Boxplots
Useful for comparing the same numerical variable between multiple groups. It gives a systematic way to identify outliers.

To construct:
1. Calculate Min, $Q_{1}$, Median, $Q_{3}$, Max
2. Draw a box between $Q_{1}$ and $Q_{3}$ and add a line at the median
3. Obtain "fences" at $Q_{1}-1.5(\text{IQR})$ and $Q_{3}+1.5(IQR)$
	- Box and all non-outlier values are in-between the fences
4. Draw a line from each end of the box out to the closest data value inside the "fence"
5. Data values outside of the "fences" are represented by dots—these are the outliers.
![[boxplots.png]]
![[boxplots2.png]]
### Scatterplots
Used to visualize the relationship between two numerical variables plotted on the xy-plane.
- X = explanatory/predictor variable (x-axis)
- Y = response/dependent variable (y-axis)
When the x-axis is time, this is called a time plot/series.

To construct:
1. Obtain $x_{i}$ and $y_{i}$ for each $i^{th}$ subject
2. Arrange into $(x,y)$ pairs: $(x_{1},y_{2}),\dots,(x_{n},y_{n})$
3. Plot each $(x,y)$ pair as a point
![[scatterplots.png]]
- In the descriptive setting, use scatterplots to understand the general relationship between two variables
- In the inferential setting, we develop a model for the relationship between 2 variables of the form: $Y=g(X)+\epsilon$ where $g(\cdot)$ is some function and $\epsilon$ is random error/noise.
	- Use scatterplots to help learn about the form of $g(\cdot)$