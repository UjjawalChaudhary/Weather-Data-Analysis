# Weather Data Analysis

## Project Overview

This project is a Python-based weather data analysis project that utilizes Pandas for data manipulation, NumPy for statistical analysis, and Matplotlib for data visualization. The goal is to explore historical weather patterns, analyze monthly and seasonal trends, and identify extreme weather events through data-driven insights.

## Objectives

- Load and inspect weather data
- Clean and preprocess the dataset
- Calculate descriptive statistics using NumPy
- Perform monthly and seasonal analysis
- Visualize weather trends using Matplotlib
- Identify extreme temperature and precipitation events

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

## Dataset Features

The dataset contains the following weather attributes:

- Date
- Temperature
- Humidity
- Precipitation

## Project Workflow

### 1. Data Loading and Inspection

- Loaded the dataset using Pandas
- Displayed the first few records using `head()`
- Examined dataset structure using `info()`
- Generated summary statistics using `describe()`

### 2. Data Cleaning

- Checked for missing values
- Verified data quality
- Converted the date column to datetime format

### 3. Descriptive Statistics

Using NumPy, the following statistics were calculated:

- Mean
- Median
- Standard Deviation

For:

- Temperature
- Humidity
- Precipitation

### 4. Monthly Analysis

- Extracted month values from the date column
- Grouped data by month using Pandas
- Calculated average temperature, humidity, and precipitation for each month

### 5. Seasonal Analysis

- Categorized data into:
  - Winter
  - Spring
  - Summer
  - Autumn
- Compared average weather conditions across seasons

### 6. Data Visualization

#### Temperature Trend Analysis

A line chart was created to visualize monthly average temperature trends throughout the year.

#### Precipitation Analysis

A bar chart was created to compare average monthly precipitation levels.

#### Temperature Distribution

A histogram was created to analyze the distribution of temperature values.

## Visualizations

### Temperature Trend

![Temperature Trend](temperature_trend.png)

### Monthly Precipitation

![Precipitation Analysis](precipitation_barplot.png)

### Temperature Distribution

![Temperature Distribution](temperature_distribution.png)

### 7. Extreme Weather Detection

NumPy percentile analysis was used to identify:

- Extreme hot days (top 5% temperature values)
- Heavy rainfall days (top 5% precipitation values)

## Project Files

- `Weather_Data_Analysis.ipynb`
- `weather_data_analysis.py`
- `weather_data_project.csv`
- `temperature_trend.png`
- `precipitation_barplot.png`
- `temperature_distribution.png`

## Key Findings

- Average temperature was approximately **25°C**.
- Average humidity was approximately **65%**.
- Summer recorded the highest temperatures.
- Winter recorded the lowest temperatures.
- Autumn showed the highest precipitation levels.
- Seasonal weather patterns were clearly visible across the dataset.
- Extreme weather events were successfully identified using percentile-based filtering.

## Conclusion

This project demonstrates how Python can be used for real-world weather data analysis through data cleaning, statistical analysis, grouping operations, and visualization techniques. The analysis provided valuable insights into monthly and seasonal weather patterns while identifying extreme weather conditions using NumPy-based statistical methods.

## Future Improvements

- Analyze multi-year weather data
- Add advanced visualizations using Seaborn
- Build an interactive dashboard using Power BI or Streamlit
- Perform weather forecasting using Machine Learning

---

### Author

**Ujjawal Chaudhary**

### Tools & Libraries

Python | Pandas | NumPy | Matplotlib | Google Colab
