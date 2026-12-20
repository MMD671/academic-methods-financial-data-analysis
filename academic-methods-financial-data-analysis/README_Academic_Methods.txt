FINANCIAL DATA ANALYSIS – PROJECT README Academic Methods | Winter
Semester 2026/2027 Otto von Guericke University Magdeburg Student ID:


1.  PROJECT OVERVIEW

This project examines the historical stock performance of five companies
listed in the FTSE 100 over an approximately five-year period. Python
was used to retrieve financial data, calculate monthly returns, produce
visualisations, calculate descriptive statistics, and estimate CAPM and
Fama–French regression models.

2.  ASSIGNED DATASET

The analysis uses the dataset assigned to Student ID:

Company Yahoo Finance ticker National Grid NG.L RELX REL.L Lloyds
Banking Group LLOY.L BAE Systems BA.L NatWest NWG.L

Assigned market index: FTSE 100 (^FTSE).

3.  DATA SOURCES AND METHODOLOGY

3.1 Historical prices and monthly returns

Daily historical prices were retrieved using the yfinance Python
library. The daily observations were converted to month-end prices, and
monthly returns were calculated as the percentage change between
consecutive month-end prices.

3.2 Price development and descriptive statistics

A line chart was created to show the price development of the five
assigned stocks and saved as a PNG image. For each stock, the average
monthly return and the standard deviation of monthly returns were
calculated and exported to Excel.

3.3 CAPM regression

A CAPM regression was estimated for each stock using its excess monthly
return as the dependent variable and the FTSE 100 excess monthly return
as the explanatory variable. The estimated beta measures the stock’s
sensitivity to movements in the FTSE 100 market proxy.

3.4 Fama–French three-factor regression

A three-factor regression was estimated for each stock using the market
factor (Mkt-RF), size factor (SMB), and value factor (HML). Regression
tables were exported to Excel.

Factor-data note: The code used the European three-factor dataset from
the Kenneth R. French Data Library as a regional proxy. The factor
series are reported in US dollars and use the US one-month Treasury bill
rate. The stock and FTSE series are UK market data, so this currency and
risk-free-rate difference is a methodological limitation when
interpreting the Fama–French estimates.

3.5 Jointplots

Five jointplots were produced, one for each stock, to show the
relationship between its monthly returns and FTSE 100 monthly returns.
Each jointplot contains a central scatter plot and marginal histograms.

4.  FINDINGS

Insert the calculated values from the Python notebook before submitting:

-   Stock with the highest average monthly return: BAE Systems
-   Stock with the highest CAPM beta: NatWest
-   Model with the higher R-squared: Fama-French 

5.  PYTHON LIBRARIES

The analysis uses yfinance for financial data retrieval; pandas and
NumPy for data handling and numerical calculations; Matplotlib and
Seaborn for visualisation; statsmodels for regression analysis; and
openpyxl for Excel export.

6.  CONCLUSION

The project applies Python to financial data analysis by combining
historical price data, monthly return calculations, descriptive
statistics, visualisation, and regression modelling. It compares the
relationship between the returns of the selected FTSE 100 stocks and
market-related factors, while recognising the limitations of the factor
dataset used.
