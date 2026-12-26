Pakistan CPI Inflation Forecasting

A time-series forecasting project exploring machine learning approaches to predict annual Consumer Price Index (CPI) inflation in Pakistan using public World Bank macroeconomic data.

Overview

Economic time-series data often experiences structural breaks, such as the supply and demand shocks during the COVID-19 period. This notebook builds lagged features and shock indicators to compare linear and tree-based forecasting models.

Approach

• Data Source: Public CPI inflation series (FP.CPI.TOTL.ZG) fetched via the World Bank data reader library.
• Feature Engineering: 1-year and 2-year lagged inflation rates, 3-year rolling averages, and a binary structural shock indicator for the 2020–2023 window.
• Models Evaluated: Ridge Regression and Random Forest Regressor.
• Evaluation Metric: Mean Absolute Error (MAE) on out-of-sample test years.

How to Run

1. Install the required libraries:
pip install pandas numpy pandas-datareader scikit-learn matplotlib
2. Open inflation_forecasting.ipynb in Jupyter Notebook or Google Colab and run all cells.
