# minimum-wage-restaurant-inflation
Analysis of how state minimum wage increases affect food-away-from-home inflation across U.S. metro areas, 2010-2019

## Do Minimum Wage Increases Raise Local Restaurant Prices?
This project analyzes whether state minimum wage increases lead to higher restaurant-price inflation in affected metropolitan areas.

Using metro-level Food Away From Home CPI data and state minimum wage schedules, I construct a panel dataset covering U.S. metropolitan areas from 2010–2019 and estimate fixed-effects and event-study models to measure how restaurant-price inflation responds to minimum wage increases.

## Research Question
Do minimum wage increases cause restaurants to raise prices?

Specifically:
Do metropolitan areas in states that raise the minimum wage experience higher food-away-from-home inflation relative to areas without contemporaneous increases?

## Data
### Minimum Wage Data
State minimum wage schedules collected from publicly available datasets covering 2007–2019.

Variables include:
State
Year
Minimum wage level
Indicator for wage increases

### CPI Data
Bureau of Labor Statistics CPI data for:
Food Away From Home (restaurant prices)
for 17 U.S. metropolitan areas.

Variables include:
Metro area
Month
CPI level
Computed inflation rate

## Methodology
Steps:
1. Clean and reshape raw CPI and minimum wage data
2. Construct a metro-by-time panel dataset
3. Identify the first minimum wage increase for each state
4. Create event time indicators relative to the treatment year
5. Estimate regressions

## Tools and Libraries
Python
* pandas
* numpy
* statsmodels
* matplotlib
Techniques:
* Data cleaning and reshaping
* Panel data construction
* Event-study design
* Fixed-effects regression
