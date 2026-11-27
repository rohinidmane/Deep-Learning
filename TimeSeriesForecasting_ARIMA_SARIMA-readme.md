# 📈 Time Series Forecasting using ARIMA and Seasonal ARIMA (SARIMA)

This project demonstrates time series analysis and sales forecasting using **ARIMA and Seasonal ARIMA (SARIMA)** models. It uses monthly champagne sales data to understand trends, check stationarity, analyze autocorrelation, and forecast future sales.

## 📊 What This Project Does

- Loads and cleans monthly champagne sales data.
- Converts date columns into a datetime format.
- Visualizes sales trends over time.
- Checks time series stationarity using the Augmented Dickey-Fuller (ADF) test.
- Performs differencing to make the data stationary.
- Analyzes ACF and PACF plots.
- Builds ARIMA and SARIMA forecasting models.
- Compares actual sales with predicted sales.
- Generates future sales forecasts.

## 🔄 Time Series Forecasting Workflow

Import Required Libraries  
⬇️  
Load Champagne Sales Dataset  
⬇️  
Data Cleaning and Preprocessing  
⬇️  
Convert Month into Datetime Format  
⬇️  
Visualize Sales Data  
⬇️  
Check Stationarity using ADF Test  
⬇️  
Perform Differencing  
⬇️  
Analyze ACF and PACF Plots  
⬇️  
Build ARIMA and SARIMA Models  
⬇️  
Model Evaluation using AIC and BIC  
⬇️  
Forecast Future Sales  
⬇️  
Visualize Actual vs Predicted Sales

## 📊 Dataset Information

**Dataset:** Perrin Freres Monthly Champagne Sales

- Contains monthly champagne sales records.
- Includes monthly dates and corresponding sales values.
- Time period: Monthly observations.
- Target Variable: `Sales`
- Date Column: `Month`

**Data Preprocessing:**
- Renames dataset columns to `Month` and `Sales`.
- Removes the last two unnecessary rows.
- Converts the `Month` column into datetime format.
- Sets `Month` as the DataFrame index.
- Uses monthly sales data for time series analysis.

## 🧠 Key Concepts Covered

### 1. Time Series Analysis
- Time series analysis studies data collected over regular time intervals.
- Helps identify trends, seasonal patterns, and changes over time.
- Commonly used in sales forecasting, stock analysis, and demand prediction.

### 2. Stationarity
- A stationary time series has statistical properties that remain relatively constant over time.
- Its mean and variance should be stable, with no systematic trend or changing seasonality.
- ARIMA modeling generally requires a stationary series after differencing.

### 3. Augmented Dickey-Fuller (ADF) Test
- A statistical test used to check whether a time series contains a unit root.
- Helps determine whether the data is stationary or non-stationary.

**Hypotheses:**
- H₀: The time series is non-stationary.
- H₁: The time series is stationary.

**p-value Interpretation:**
- p-value ≤ 0.05: Reject H₀; evidence supports stationarity.
- p-value > 0.05: Fail to reject H₀; evidence suggests non-stationarity.

### 4. Differencing
- Differencing helps remove trends and make time series data stationary.
- First differencing calculates the difference between consecutive observations.
- Seasonal differencing calculates the difference between observations 12 months apart.

**First Differencing:**

`Sales - Sales.shift(1)`

**Seasonal Differencing:**

`Sales - Sales.shift(12)`

### 5. Autocorrelation Function (ACF)
- Measures the correlation between a time series and its lagged values.
- Helps identify patterns and relationships between observations.
- Commonly used to determine the MA (q) order.

### 6. Partial Autocorrelation Function (PACF)
- Measures the correlation between observations after removing the effects of intermediate lags.
- Helps identify the AR (p) order.
- Useful for selecting ARIMA model parameters.

### 7. ARIMA Model
- ARIMA stands for AutoRegressive Integrated Moving Average.
- Used for forecasting non-seasonal time series data.
- It contains three parameters:

  - **p:** Number of autoregressive lags.
  - **d:** Degree of differencing.
  - **q:** Number of moving average lags.

### 8. Seasonal ARIMA (SARIMA)
- SARIMA extends ARIMA by including seasonal patterns.
- Useful for time series data with repeating seasonal behavior.
- Uses the parameters `(p, d, q)` and seasonal parameters `(P, D, Q, s)`.
- In this project, the seasonal period is 12 months.

### 9. Model Evaluation – AIC and BIC
- AIC (Akaike Information Criterion) measures model quality while considering model complexity.
- BIC (Bayesian Information Criterion) also penalizes model complexity.
- Lower AIC and BIC values are generally preferred when comparing models fitted to the same data.

### 10. Forecasting
- Uses trained time series models to predict future sales.
- Compares actual sales with forecasted values.
- Visualizes predictions to understand model behavior.

## 🛠️ Tech Stack

- **Python** – Programming language
- **NumPy** – Numerical operations
- **Pandas** – Data loading and preprocessing
- **Matplotlib** – Data visualization
- **Statsmodels** – ARIMA, SARIMA, and statistical testing
- **ADF Test** – Stationarity testing

## 📈 Machine Learning Operations Performed

| Operation | Function / Class | Purpose |
|---|---|---|
| Dataset Loading | `pd.read_csv()` | Loads champagne sales data |
| Column Renaming | `df.columns` | Renames dataset columns |
| Data Cleaning | `df.drop()` | Removes unnecessary rows |
| Date Conversion | `pd.to_datetime()` | Converts dates into datetime format |
| Index Setting | `df.set_index()` | Sets Month as the time series index |
| Data Summary | `df.describe()` | Displays statistical information |
| Data Visualization | `df.plot()` | Visualizes monthly sales |
| Stationarity Test | `adfuller()` | Checks whether data is stationary |
| First Differencing | `df['Sales'].shift(1)` | Removes trend through differencing |
| Seasonal Differencing | `df['Sales'].shift(12)` | Removes yearly seasonal patterns |
| ACF Plot | `plot_acf()` | Analyzes autocorrelation |
| PACF Plot | `plot_pacf()` | Analyzes partial autocorrelation |
| ARIMA Model | `sm.tsa.arima.ARIMA()` | Builds a non-seasonal forecasting model |
| SARIMA Model | `sm.tsa.statespace.SARIMAX()` | Builds a seasonal forecasting model |
| Model Fitting | `model.fit()` | Estimates model parameters |
| Model Summary | `results.summary()` | Displays statistical model results |
| Forecasting | `results.predict()` | Generates predicted sales |
| Model Comparison | AIC and BIC | Compares model fit and complexity |
| Forecast Visualization | `df[['Sales','forecast']].plot()` | Compares actual and predicted sales |

## 💡 Key Learnings

1. Understanding time series data and forecasting techniques.
2. Learning how to clean and preprocess date-based datasets.
3. Understanding stationarity and the Augmented Dickey-Fuller test.
4. Applying first and seasonal differencing.
5. Understanding ACF and PACF plots for model identification.
6. Learning ARIMA and SARIMA model parameters.
7. Building forecasting models using Statsmodels.
8. Evaluating models using AIC, BIC, and residual diagnostics.
9. Visualizing actual and forecasted sales values.

## 📁 Project Structure

```text
ARIMA-SARIMA-Forecasting/
│
├── perrin-freres-monthly-champagne-.csv
│
├── ARIMA_SARIMA.ipynb
│
└── README.md
```

## 🚀 Future Improvements

- Compare different ARIMA and SARIMA parameter combinations.
- Use automated parameter selection with `auto_arima`.
- Evaluate forecasting performance using MAE, MSE, and RMSE.
- Forecast sales for longer future periods.
- Compare ARIMA, SARIMA, and other forecasting models.
- Build an interactive sales forecasting dashboard.
- Use updated sales data to improve forecasting accuracy.