# forecasting-grid-age-of-ai

This project forecasts next-day electricity demand for CAISO (California) and ERCOT (Texas).

## Files

- Week 1: Data audit and initial observations
- Week 2: Seasonal-naive and linear-regression forecasts
- Week 3: Gradient boosting, neural network, and weather experiment
- Week 4: Final locked-test evaluation, high-demand analysis, and prediction intervals

## Data 
- U.S. Energy Information Administration Form EIA-930 Hourly Electric Grid Monitor
- Open-Meteo historical weather data used only for the Week 3 weather experiment

## Main Finding
The CAISO boosting model had a 4.27% MAPE on the locked test, while the ERCOT linear model had a 6.21% MAPE. Both models performed worse during high-demand summer hours, so they should be used as a planning baseline rather than a replacement for operator forecasts. 

## Data
To run "Reproduce Main Results Table", download the EIA Form 930 Balance CSV files for 2020–2025 and place them in a folder named "data" next to the notebook

The data is available from the U.S. Energy Information Administration's Hourly Electric Grid Monitor. 
