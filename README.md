# Overview
This project implements a multivariate time-series forecasting pipeline. It predicts daily average temperatures in Vancouver using a 5-year historical dataset. The core objective is to evaluate traditional statistical models against modern deep learning architectures. Specifically, it assesses their performance in capturing complex seasonal environmental patterns.

## Data & Preprocessing
- **Data Source**: [Historical Hourly Weather Data (2012-2017)](https://www.kaggle.com/datasets/selfishgene/historical-hourly-weather-data)
- **Volume**: 60 months of multivariate data including Temperature (Celsius), Humidity, and Pressure.
- **Cleaning**: Handled missing values via time-based interpolation to maintain signal integrity.
- **Resampling**: Downsampled hourly data to daily means to reduce stochastic noise.
- **Stationarity**: Conducted Augmented Dickey-Fuller (ADF) tests; identified non-stationarity ($p=0.1141$), necessitating seasonal modeling.

## Modeling Suite
The project benchmarks four distinct approaches:

- **SARIMAX**: A traditional statistical baseline using seasonal differencing.

- **FB Prophet**: An additive model optimized for yearly seasonality.

- **1D-CNN**: A convolutional network designed to extract local temporal features.

- **LSTM (RNN)**: A Long Short-Term Memory network utilized for its ability to learn long-term dependencies in sequences.


## Performance Results

The models were evaluated using **Mean Absolute Error (MAE)** on a non-shuffled, 365-day hold-out test set. The results demonstrate that deep learning architectures significantly outperform traditional statistical baselines.

| Model Category | Algorithm | MAE (Celsius) | Improvement over SARIMA |
|:---------------|:----------| :--- | :--- |
| Deep Learning  | LSTM      | **1.3656** | **~83%** |
| Deep Learning  | 1D-CNN    | 1.9428 | ~76% |
| Traditional    | Prophet   | 2.7773 | ~66% |
| Traditional    | SARIMA    | 8.1641 | Baseline |

## Key Insights
- **Deep Learning Superiority**: The LSTM model tracked actual temperatures most accurately, effectively managing the non-linear interactions between humidity, pressure, and temperature.

- **Windowing Strategy**: Implementing a 30-day sliding window allowed the neural networks to identify weather momentum better than point-to-point statistical models.

- **Multivariate Context**: Including pressure and humidity as exogenous features significantly stabilized predictions during seasonal transitions.


## Setup & Usage
1. Ensure temperature.csv, humidity.csv, and pressure.csv are located in the project root.

2. Install dependencies: pip install -r requirements.txt.

3. Execute Weather_Forecasting_Time_Series_Analysis.ipynb to view the diagnostic tests, training logs, and final comparisons.