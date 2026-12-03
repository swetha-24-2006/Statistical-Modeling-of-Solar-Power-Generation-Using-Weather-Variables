# Statistical Modeling of Solar Power Generation Using Weather Variables

## Project Overview

This project develops a statistical regression model to analyze and predict solar photovoltaic (PV) power generation using weather variables. It investigates the relationship between AC power generation, solar irradiation, ambient temperature, and module temperature using real-world solar plant data.

Multiple statistical and machine learning models are compared to identify the most accurate and interpretable model for predicting solar power output.

## Objectives

- Analyze the relationship between weather conditions and solar power generation.
- Identify the most influential weather variable affecting PV output.
- Develop and compare multiple regression models.
- Evaluate model performance using statistical selection criteria.
- Perform residual diagnostics to examine regression assumptions.
- Validate the selected model using unseen test data.

## Dataset Description

The study uses publicly available solar power plant data collected from:

- 22 solar inverters.
- One plant-level weather station.
- Data recorded at 15-minute intervals.
- Observation period: 15 May – 17 June 2020.

**Variables Used:**

| Variable | Description |
|---|---|
| AC Power | Average power generated per inverter (kW) |
| Irradiation | Plane-of-array solar irradiation (kW/m²) |
| Ambient Temperature | Surrounding air temperature (°C) |
| Module Temperature | Solar panel temperature (°C) |

After preprocessing and merging the datasets, 1,754 daytime observations were selected for regression analysis.

## Methodology

1. Data preprocessing and timestamp alignment.
2. Aggregation of power generation across 22 inverters.
3. Merging generation and weather datasets.
4. Exploratory Data Analysis (EDA) and correlation analysis.
5. Chronological training and testing split.
6. Regression model development and comparison.
7. Statistical significance testing and model selection.
8. Residual diagnostics and assumption testing.
9. Final model validation.

## Statistical Techniques and Models

The following models were evaluated:

- Simple Linear Regression
- Multiple Linear Regression
- Polynomial (Quadratic) Regression
- Ridge Regression
- Lasso Regression
- Random Forest Regression

A total of 12 model specifications were compared using:

- Adjusted R-squared
- Akaike Information Criterion (AIC)
- Bayesian Information Criterion (BIC)
- Five-fold Cross-Validation RMSE
- Nested F-tests

## Selected Statistical Model

The quadratic regression model was selected based on its accuracy, simplicity, and statistical performance.

**Regression Equation:**

P = -10.34 + 1522.81G - 288.84G²

Where:
- P = Predicted AC Power
- G = Solar Irradiation

The quadratic term captures the non-linear relationship between irradiation and solar power generation.

## Model Performance

The selected model was evaluated using an independent test dataset.

| Evaluation Metric | Result |
|---|---:|
| Test R² | 0.9915 |
| RMSE | 31.82 kW |
| MAE | 21.90 kW |
| MAPE | 4.28% |

The model explains approximately 99.15% of the variance in the unseen test observations.

It also reduces prediction RMSE by approximately 29% compared with the simple linear regression model.

## Residual Diagnostics

The selected model was evaluated using:

- Residual vs Fitted Plot
- Normal Q-Q Plot
- Scale-Location Plot
- Residual Histogram
- Autocorrelation Function (ACF)
- Breusch-Pagan Test
- Durbin-Watson Test
- Variance Inflation Factor (VIF)
- Cook's Distance

The analysis identified heteroscedasticity, non-normality, and positive autocorrelation. HC3 robust and Newey-West HAC standard errors were used to improve statistical inference.

## Key Findings

- Solar irradiation is the dominant factor influencing PV
