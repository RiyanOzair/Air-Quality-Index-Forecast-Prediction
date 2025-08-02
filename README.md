# Air Quality Index Forecast Prediction using FB Prophet Model

This project implements an Air Quality Index (AQI) forecasting system using Facebook's Prophet time series forecasting model. The project focuses on predicting benzene (C6H6) concentrations in air quality data.

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Data Preprocessing](#data-preprocessing)
- [Model Implementation](#model-implementation)
- [Results](#results)
- [Future Work](#future-work)

## Overview

Air quality prediction is crucial for environmental monitoring and public health. This project uses the Facebook Prophet model to forecast air quality index values, specifically focusing on benzene concentration levels. The model can predict future air quality trends based on historical data patterns.

## Dataset

The project uses the `AirQualityUCI.csv` dataset which contains:
- **Date and Time**: Timestamp information for each measurement
- **Multiple Air Quality Indicators**: Including CO, benzene (C6H6), NOx, NO2, and other pollutants
- **Sensor Readings**: Various air quality sensor measurements

### Key Features:
- Benzene concentration (C6H6(GT)) - Primary target variable
- Date and Time information for time series analysis
- Multiple air quality parameters for comprehensive analysis

## Features

- **Data Cleaning**: Handles missing values represented as -200 in the dataset
- **Time Series Processing**: Converts date/time formats for Prophet model compatibility
- **Outlier Detection**: Uses boxplots to identify outliers in the data
- **Forecasting**: Predicts future air quality values using FB Prophet
- **Visualization**: Provides comprehensive plots of forecasts and trend components

## Installation

### Required Libraries

```bash
pip install pandas numpy matplotlib seaborn prophet
```

### Dependencies
- `pandas`: Data manipulation and analysis
- `numpy`: Numerical computations
- `matplotlib`: Data visualization
- `seaborn`: Statistical data visualization
- `prophet`: Time series forecasting
- `warnings`: Warning control

## Usage

1. **Clone or download the project files**
2. **Ensure the dataset `AirQualityUCI.csv` is in the project directory**
3. **Run the Jupyter notebook `Air_Quality_Index_Prediction.ipynb`**

```python
# Basic usage example
import pandas as pd
from prophet import Prophet

# Load and preprocess data
df = pd.read_csv('AirQualityUCI.csv', sep=';', decimal=',')
# ... preprocessing steps ...

# Create Prophet model
model = Prophet()
model.fit(data)

# Make predictions
future = model.make_future_dataframe(periods=365, freq='H')
forecast = model.predict(future)
```

## Data Preprocessing

### 1. Data Loading and Initial Cleaning
- Loads CSV data with proper separators and decimal formatting
- Removes irrelevant columns (`Unnamed: 15`, `Unnamed: 16`)
- Identifies and handles duplicate records

### 2. Missing Value Treatment
- **Problem**: Missing values coded as -200 instead of NaN
- **Solution**: 
  - Replace -200 values with NaN
  - Use median imputation for missing values (chosen after outlier analysis)
  - Applied to all numeric columns

### 3. Date/Time Processing
- Converts date format from DD/MM/YYYY to standard datetime
- Combines date and time into single datetime column
- Creates Prophet-compatible format with 'ds' (datestamp) and 'y' (target) columns

### 4. Outlier Analysis
- Uses boxplots to visualize outliers across all features
- Informs decision to use median imputation over mean imputation

## Model Implementation

### Facebook Prophet Model
The project uses FB Prophet for time series forecasting because:
- **Handles seasonality**: Automatically detects yearly, weekly, and daily patterns
- **Robust to missing data**: Works well with gaps in time series
- **Trend flexibility**: Adapts to changing trends in the data
- **Easy interpretation**: Provides decomposable forecast components

### Model Configuration
```python
model = Prophet()
model.fit(data)  # data contains 'ds' and 'y' columns
```

### Prediction Generation
- Creates future dataframe for 365 hourly periods
- Generates forecasts with confidence intervals
- Provides point estimates (`yhat`) and uncertainty bounds (`yhat_lower`, `yhat_upper`)

## Results

### Forecast Output
The model provides:
- **Point Forecasts**: Best estimate predictions (`yhat`)
- **Confidence Intervals**: Lower and upper bounds for predictions
- **Trend Decomposition**: Separates overall trend from seasonal patterns

### Visualizations
1. **Main Forecast Plot**: Shows historical data with future predictions
2. **Component Plots**: Breaks down forecast into:
   - Overall trend
   - Seasonal patterns (yearly, weekly, daily if applicable)
   - Holiday effects (if configured)

### Key Findings
- Successfully forecasted benzene concentration levels for 365 future hourly periods
- Model captures underlying trends and seasonal patterns in air quality data
- Provides uncertainty quantification through confidence intervals

## Code Structure

```
Air Quality Index Prediction/
├── Air_Quality_Index_Prediction.ipynb    # Main notebook
├── AirQualityUCI.csv                      # Dataset
├── README.md                              # This file
```

### Notebook Sections:
1. **Data Import and Setup**
2. **Data Collection and Preprocessing**
3. **Missing Value Treatment**
4. **Date/Time Processing**
5. **Prophet Model Implementation**
6. **Future Predictions**
7. **Visualization and Analysis**

## Future Work

### Potential Enhancements:
1. **Multi-variate Forecasting**: Include multiple air quality indicators
2. **External Regressors**: Add weather data, traffic patterns, industrial activity
3. **Model Comparison**: Compare Prophet with ARIMA, LSTM, or other time series models
4. **Real-time Predictions**: Implement streaming data processing
5. **Alert System**: Create threshold-based air quality alerts
6. **Spatial Analysis**: Incorporate geographic/location-based factors

### Model Improvements:
- Hyperparameter tuning for Prophet model
- Cross-validation for model evaluation
- Feature engineering for additional predictors
- Ensemble methods combining multiple models

## Contributing

Feel free to contribute to this project by:
- Improving data preprocessing techniques
- Adding new forecasting models
- Enhancing visualization capabilities
- Adding model evaluation metrics

## License

This project is open source and available under the MIT License.

## Contact

For questions or suggestions regarding this project, please create an issue in the repository.

---

**Note**: This project is for educational and research purposes. For critical air quality monitoring applications, please consult with environmental specialists and use certified monitoring equipment.
