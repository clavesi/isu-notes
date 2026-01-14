---
tags:
  - ECON102
  - Notes
---
# The CPI and the Cost of Living
## The Consumer Price Index
The **Consumer Price Index** is a measure of the average of the prices paid by urban consumers for a fixed *market basket* of consumption goods and services and is calculated by the Bureau of Labor Statistics

It's defined to equal 100 for a period called the **reference base period**. The current reference base period is 1982-1984. That is, the CPI equals 100 on the average over the 36 months from 1982-1984. In July 2019, the CPI was 256.6, meaning it was 156.6 percent higher than the average during 1982-1984. In June 2019, it was 256.1, showing that it increased by 0.5 percentage points in July.

![[FG_23_002.png]]

Constructing the CPI involves three stages
- Selecting the market basket
	- This basket contains the goods and services represented in the index and the relative importance attached to each of them, i.e. if the average household spends 2% on public transport, the CPI places a weight of 2% on those prices in its calculation. The market basket is not updated every month.
- Conducting the monthly price survey
	- BLS employees check the prices of the 80,000 goods and services in the CPI market basket in 30 metro areas, recording any changes in price, quality, size, weight, and packaging of each item.
- Calculating the CPI
	- Find the cost of the CPI market basket at reference base period prices
	- Find the cost of the CPI market basket at current period prices
	- Calculate the CPI for the reference base period and the current period

> [!tip] CPI
> $$
> \mbox{CPI = } \frac{\mbox{Cost of CPI basket at current period prices}}{\mbox{Cost of CPI basket at base period prices}} * 100
> $$

The CPI is a measure of the **price level**, an average of the level of prices during a given period.

The **inflation rate** is a measure of the percentage change in the price level from one period to the next.
> [!tip] Inflation
> $$
> \mbox{Inflation rate = }\frac{\mbox{CPI in current year}-\mbox{CPI in previous year}}{\mbox{CPI in previous year}}*100
> $$
## The CPI and Other Price Level Measures
The CPI is not a perfect *cost of living index* for two broad reasons:
- It does not try to measure all the changes in the cost of living. For example, the cost of living rises in a severe winter as people buy more natural gas and electricity to heat their homes. A rise in the prices of these items increases the CPI. But the increased quantities of natural gas and electricity bought don’t change the CPI because the CPI market basket is fixed.
- Measurements are not always accurate, creating a possible bias. A congressional commission calculated that the CPI overstated inflation by 1.1 percentage points a year in 1996.
	- **New Goods Bias** - Every year, some new goods appear and some old ones disappear (Walkman vs Spotify). This tends to create an upward bias into the CPI and its measure of inflation.
	- **Quality Change Bias** - Things like cars, smartphones, and laptops get better every year, but they also add to the cost. To the extent that a price rise is a payment for improved quality, it is not inflation. The CPI probably counts too much of any price rise as inflation and so overstates inflation
	- **Commodity Substitution Bias** - Changes in relative prices lead consumer to change what they buy. Suppose you switch from carrots which increased in price to broccoli which remains at the same price. You spend the same amount on vegetables. The CPI says that the price of vegetables has increased because it ignores your substitution between goods.
	- **Outlet Substitution Bias** - With higher prices, people use discount stores more frequently. The CPI still sees an increase because it ignores outlet substitution. The rise of online shopping has made this even more serious of a bias.

A bias in the CPI has two main undesirable consequences: It leads to
- Distortion of private contracts
	- The book uses an example of the United Auto Workers union signing a contract with Ford that uses the CPI to increase wages over the duration of the contract and then says that's a bad thing??? oh no, workers might get paid more because the CPI is biased!!!
- Increases in government outlays and decreases in taxes
	- The CPI is used to adjust the incomes of the 63 million Social Security beneficiaries, 40 million food stamp recipients, and 18 million retired former military personnel and federal civil servants, and the budget for 31 million school lunches. About a third of federal government outlays are linked directly to the CPI.
	- It's also used to adjust the income levels at which higher tax rates apply. To the extent that the CPI is biased upward, the tax adjustments over-compensate for rising prices and decrease the amount paid in taxes.

Three alternative measures of the price level
- **Chained Consumer Price Index (C-CPI)**
	- A measure of the price level calculated using current month and previous month prices and expenditures. It's "chained" because the inflation rate calculated for the current month is linked back to a reference base month. Because it uses current period expenditures that are updated monthly, the C-CPI avoids the bias in the CPI. Its weakness is that it gets revised several times as the data on recent expenditures get revised.
- **Personal Consumption Expenditures Price Index (PCEPI)**
	- An average of the current prices of goods and services included in the consumption expenditure component of GDP expressed as a percentage of base year prices. It uses current quantities like the C-CPI to avoid the bias in the CPI.
- **PCEPI Excluding Food and Energy**
	- Food and energy prices fluctuate much more than other prices and their changes can obscure the underlying trend in the price level. By excluding them, the price level and inflation rate can be seen more clearly. The percentage change here is called the *core inflation rate*.
![[FG_23_003.png]]
## Nominal and Real Values
To compare dollar amounts at different dates, we need to know the CPI at those dates. 
In 2019, the CPI was 255.2 and in 1919 it was 17.4 By using these numbers we can calculate that prices on average were 14.7 times higher in 2019 than in 1919. We can then use that to convert, for example, the price of a 2-cent stamp in 1919 into its 2019 equivalent, which gives us 29 cents. Although, it *actually* cost 55 cents in 2019, meaning that it cost 26 cents less in 1919.
We can do a similar calculate the other way, converting the 2019 price to its 1919 equivalent and get 3.75 cents. The interpretation of this number is that you pay the *equivalent* of 3.75 cents in 1919 dollars. Your *real* price of a stamp is 3.75 cents expressed in 1919 dollars.

A *nominal* value is one that is expressed in current dollars.
A *real* value is one that is expressed in the dollars of a given year.

Macroeconomics makes a big issue of the distinction between nominal and real values
- Nominal GDP and real GDP
	- We can interpret real GDP in 2019 as nominal GDP in 2019 multiplied by the ratio of a price index in 2012 to its value in 2019. The price index used is the **GDP price index**, which is the average of the current prices of all the goods and services included in GDP expressed as a percentage of the base year prices.
> [!tip] GDP price index
> $$
> \mbox{GDP price index = }\frac{\mbox{Nominal GDP}}{\mbox{Real GDP}}*100
> $$
- The nominal wage rate and the real wage rate
	- To calculate the real wage rate relevant to a consumer, we divide the nominal wage rate by the CPI. In 2018, the nominal wage rate of production workers was $22.67 and CPI was 251, so the real wage rate in 2018 was $9.03.
	- Because we measure the real wage rate in constant base period dollars, a change in the real wage rate measures the change in the quantity of goods and services than an hour's work can buy. In contrast, a change in the nominal wage rate measures a combination of the same change and a change in the price level. So the real wage rate removes the effects of inflation from the changes in the nominal wage rate.
> [!tip] Real wage rate
> $$
> \mbox{Real wage rate in 2018 = }\frac{\mbox{Nominal wage rate in 2018}}{\mbox{CPI in 2018}}*100
> $$
- The nominal interest rate and real interest rate
	- A **nominal interest rate** is the dollar amount of interest expressed as a percentage of the amount loaned. For example, suppose that you have $1,000 in a bank deposit on which you receive interest of $50 a year. The nominal interest rate is 5%.
	- A **real interest rate** is the goods and services forgone in interest expressed as percentage of the amount loaned. Continuing with above, at the end of one year your bank deposit has increased to $1,050. Suppose that during the year prices increased by 3%, so now you need $1,030 to buy what $1,000 would have bought a year earlier. How much interest did you really receive? The answer is $20, or a rate of 2% per year. Real interest rate = nominal interest rate - inflation rate.
	- When the inflation rate is high, the gap between the real interest rate and nominal interest rate is large.