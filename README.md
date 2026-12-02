# Grounded: How Weather Drives U.S. Flight Delays

An exploratory analysis of **U.S. domestic flights joined with NOAA daily weather**, asking how much rain, wind, and snow raise the odds of a delayed departure and what else predicts delays.

## Key findings
**Weather multiplies delay risk.** Share of flights departing 15+ minutes late:

| Condition | Delay rate |
|---|---|
| No precipitation | 14.8% |
| 2+ inches of precipitation | **32.6%** |
| Average wind 0–5 mph | 13.3% |
| Average wind 20+ mph | **36.1%** |
| No snow | 16.2% |
| 5+ inches of snow | **40.2%** |

- **Arrival delay is mostly inherited:** a linear model on departure delay, taxi-out time, air time, and distance explained **93% of the variance** in arrival delay (R² = 0.93)
- **Predicting *whether* a flight is delayed is hard:** a random-forest classifier reached 57% accuracy and 0.50 F1, and weather variables carried real but limited signal

## Notebooks
1. [Data cleaning and encoding](01_data_cleaning_and_encoding.ipynb): data-quality checks (including negative elapsed times), one-hot encoding, imbalance checks
2. [Correlation analysis](02_correlation_analysis.ipynb)
3. [Weather and delays](03_weather_and_delays.ipynb): delay rates binned by precipitation, wind, and snow
4. [PCA and arrival-delay regression](04_pca_and_arrival_delay_regression.ipynb)
5. [Random forest regression](05_random_forest_regression.ipynb): 3-fold CV and grid search on about 485K flights
6. [Delay classification](06_delay_classification.ipynb): random forest with feature importances

<sub>Public Kaggle flight datasets joined with NOAA weather data (not redistributed here). Built for AI for Leaders (DX699), M.S. in Data Science and Artificial Intelligence, Boston University, 2025–2026.</sub>
