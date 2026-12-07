# Electricity Emissions in the United States: An Analysis of Time-Series Forecasting ​Methods Across Energy Categories
## ADS-506 Final Team Project

This project is a part of the ADS-506 course in the Applied Data Science Program at the University of San Diego.

**Project Status: [Active]**

## Installation and Instructions

To use this project, first clone the repository on your device using the command below:

```bash
git clone https://github.com/JamesShoenhair/ADS506_Team8
   ```
Then:
1. Install R and RStudio.
2. Install the required R packages:

```r
   install.packages(c(
     "tidyverse",
     "tsibble",
     "feasts",
     "fable",
     "fabletools",
     "skimr",
     "tseries",
     "urca",
     "gt",
     "ggtime"))
   ```
3. Save `release_us_subnational_generation_monthly.csv` in the same project working directory as `ADS506_Team8_FinalProject.qmd`.
4. Run all code cells in `ADS506_Team8_FinalProject.qmd` from beginning to end in RStudio to reproduce the analysis (exploratory visualizations, model diagnostics, comparison tables, forecast plots, etc.).

## Project Introduction / Objective

Electricity generation is a major source of U.S. greenhouse gas emissions, and these emissions vary by energy source and time of year. This project uses Ember’s monthly U.S. electricity data from January 2001 through August 2026 to examine emissions from fossil fuels and clean energy. The two series differ substantially in scale and exhibit different long-term trends, although both demonstrate annual seasonality.

The main objective is to identify the most accurate forecasting model for each energy category and determine whether the same approach is best-suited to both categories. The selected models are then used to generate 12-month forecasts that could help analysts anticipate monthly emissions levels and seasonal peaks.

## Contributions
- Aishwarya Kuduvalli
- Brendan Robinson
- James Shoenhair

## Methods Used 

- Data cleaning
- Pre-processing
- Exploratory data analysis
- STL decomposition
- Stationary testing
- Seasonal and ordinary differencing
- Time series forecasting (TSLM, ETS, seasonal ARIMA)
- Residual diagnostics and Ljung-Box testing
- Logarithmic and Box-Cox transformations
- Model performance evaluation and selection
- Future forecasting

## Technologies 

- R
- RStudio
- GitHub
- Posit Cloud

## Project Description

Data source: [Ember Monthly Electricity Data](https://ember-energy.org/data/monthly-electricity-data/)

Ember's U.S. monthly electricity dataset is made up of 214,013 observations and includes 17 variables (date, state (+ US total), and electricity generation and emissions information). Data is recorded at monthly intervals (January 2001 to August 2026), by state and energy source. 

Energy sources include fossil fuels (coal, gas, other) and clean energy (hydro, bioenergy, other renewables, nuclear power). The final subset for analysis includes 616 observations, or 308 per energy category at the national level. 

### Questions and methods 

Questions explored include how historical trends and other patterns differ between the fossil fuels and clean energy time series, which time-series forecasting methods best-predict emissions for each category, and whether the same forecasting approach is best suited to both series. The analysis involved:

- Preparing the data for modelling (cleaning, subsetting, and evaluating data quality + addressing issues)
- Exploratory data analysis (STL decomposition, historical visualizations,
- Stationarity tests and seasonal + ordinary differencing
- Partitioning the data using January 2001 to August 2025 as the training period, and September 2025 to August 2026 as the 12-month test period
- Developing TSLM, ETS, and seasonal ARIMA models with automatic and manual specifications
- Reviewing residual diagnostics and data transformations
- Evaluating and comparing forecasting performance across 8 candidate models per energy category, using test-set RMSE, MAE, MAPE and MPE
- Selecting final models using test-set RMSE
- Developing 12-month test forecast plots
- Creating 12-month future forecasts

### Limitations and Next Steps

- Model evaluation used a single 12-month test period
- Model selection was dependent on the primary evaluation metric
- Residual autocorrelation in both selected models 
- Next steps could be: implementing rolling origin cross-validation, additional forecasting techniques, and external predictors
- Ongoing model re-assessment with new observations

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Acknowledgements

- ADS-506: Applied Time Series Analysis
- Ember - U.S. Monthly Electricity dataset



