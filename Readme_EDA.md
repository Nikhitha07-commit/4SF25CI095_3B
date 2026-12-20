Milestone 2: Exploratory Data Analysis (EDA) and Feature Engineering

1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) and Feature Engineering on the Metro Interstate Traffic Volume dataset.

The main objective is to understand traffic patterns, identify relationships between traffic volume and weather conditions, discover trends, and transform raw data into meaningful features using Python.

2. Dataset Description

Dataset Name: Metro Interstate Traffic Volume

Dataset Source: UCI Machine Learning Repository

Dataset Link: https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume

The dataset contains hourly traffic volume measurements recorded on the westbound I-94 highway near Minneapolis, Minnesota, along with weather conditions and holiday information.

Important Attributes

Attribute| Description
holiday| Holiday information
temp| Temperature in Kelvin
rain_1h| Rainfall recorded in one hour
snow_1h| Snowfall recorded in one hour
clouds_all| Cloud coverage percentage
weather_main| Main weather condition
weather_description| Detailed weather description
date_time| Date and time of observation
traffic_volume| Number of vehicles recorded

3. Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

4. Tasks Performed

Task 1: Dataset Selection and Understanding

- Selected the Metro Interstate Traffic Volume dataset.
- Loaded the CSV file using Pandas.
- Examined the first and last five records.
- Identified the number of rows and columns.
- Inspected column names and data types.
- Generated descriptive statistics.
- Checked dataset memory usage and unique values.

Task 2: Data Quality Assessment and Cleaning

- Identified missing and null values.
- Checked duplicate records.
- Examined inconsistent data types.
- Identified unusual and invalid values.
- Examined potential outliers.
- Applied appropriate data-cleaning techniques.

Task 3: Exploratory Data Analysis

Performed univariate, bivariate and multivariate analysis to understand traffic behaviour.

Visualizations included:

- Traffic volume distribution using histograms.
- Box plots for outlier detection.
- Traffic volume trends over time.
- Traffic volume comparison across weather conditions.
- Temperature and traffic volume relationship.
- Correlation heatmap.
- Weather condition analysis.

Task 4: Feature Engineering

Created meaningful features from the existing dataset:

1. Year
2. Month
3. Day
4. Hour
5. Weekday
6. Weekend indicator
7. Holiday indicator
8. Temperature in Celsius
9. Total precipitation
10. Precipitation indicator
11. Rush hour indicator
12. Time of day

These features help identify traffic patterns based on time, weather and holidays.

Task 5: Final Analysis and Documentation

- Validated the engineered features.
- Checked final data types and missing values.
- Compared original and transformed dataset dimensions.
- Saved the processed dataset as a CSV file.
- Summarized the findings and observations.

5. Key Objectives

- Understand real-world traffic data.
- Identify traffic patterns and trends.
- Examine the influence of weather on traffic volume.
- Understand differences between weekday and weekend traffic.
- Identify peak traffic periods.
- Create meaningful features to improve data analysis.

6. Project Files

The repository contains:

- "MileStone2.ipynb" – Python notebook containing the analysis and implementation.
- "Metro_Interstate_Traffic_Volume.csv" – Original dataset.
- "processed_traffic_data.csv" – Cleaned dataset with engineered features.
- "README_Milestone2.md" – Project documentation.

7. Tools and Execution

This project was implemented using Google Colab.

To execute the project:

1. Download the repository.
2. Open the notebook in Google Colab.
3. Upload the original CSV dataset.
4. Install the required libraries if necessary.
5. Execute the notebook cells sequentially.
6. Review the visualizations and analysis results.

8. Conclusion

This project demonstrates the application of Exploratory Data Analysis and Feature Engineering to real-world traffic data.

Through data cleaning, statistical analysis and visualization, traffic patterns and relationships between traffic volume, weather conditions and time-based attributes can be explored.

The engineered features provide additional information that makes the dataset more useful for understanding traffic behaviour and can also support future traffic analysis and prediction applications.
