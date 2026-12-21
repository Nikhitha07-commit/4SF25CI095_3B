Metro Interstate Traffic Volume Analysis

Exploratory Data Analysis (EDA) and Feature Engineering

Student Name: Nikhitha
USN: 4SF25CI095
Project: Milestone 2
Dataset: Metro Interstate Traffic Volume

---

1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) and Feature Engineering on the Metro Interstate Traffic Volume dataset.

The main purpose is to understand traffic patterns and investigate how traffic volume is related to time, weather conditions, holidays, and temperature.

Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn are used for data processing, analysis, and visualization.

2. Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Perform data cleaning and preprocessing.
- Analyze traffic patterns using visualizations.
- Identify meaningful observations from the dataset.
- Create new features using date, time, and weather information.
- Validate and save the final processed dataset.

3. Dataset Information

Dataset Name: Metro Interstate Traffic Volume

Source: UCI Machine Learning Repository

Dataset Link: https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume

Original Dataset Size:

- Rows: 48,204
- Columns: 9

The dataset contains hourly traffic volume measurements from Interstate 94 between Minneapolis and Saint Paul, Minnesota, USA.

It includes traffic information along with weather conditions and date-time details.

4. Description of Original Dataset Columns

Column| Description
holiday| Indicates holidays
temp| Temperature in Kelvin
rain_1h| Rainfall in the last hour (mm)
snow_1h| Snowfall in the last hour (mm)
clouds_all| Cloud coverage percentage
weather_main| Main weather condition
weather_description| Detailed weather description
date_time| Date and time of observation
traffic_volume| Number of vehicles recorded per hour

5. Technologies and Libraries Used

- Python: Programming language used for analysis.
- Pandas: Data loading, cleaning, manipulation, and analysis.
- NumPy: Numerical operations.
- Matplotlib: Creating graphs and visualizations.
- Seaborn: Statistical visualizations.

6. Data Loading and Initial Inspection

The dataset is loaded into a Pandas DataFrame using "read_csv()".

The following functions are used:

Function| Purpose
"head()"| Displays the first five records
"tail()"| Displays the last five records
"shape"| Shows the number of rows and columns
"columns"| Displays column names
"dtypes"| Displays data types
"info()"| Provides dataset information
"describe()"| Generates statistical summaries
"memory_usage()"| Checks memory consumption

7. Data Cleaning and Preprocessing

Data cleaning is performed to improve data quality and prepare the dataset for analysis.

7.1 Missing Value Detection

The "isnull().sum()" function is used to identify missing values in each column.

7.2 Missing Value Handling

- Numerical missing values are filled using the median.
- Categorical missing values are filled with the label "Unknown".
- Missing values are checked again after filling.

7.3 Duplicate Removal

The "duplicated()" function identifies duplicate records.

The "drop_duplicates()" function removes duplicate rows.

7.4 Data Type Conversion

- The "date_time" column is converted into datetime format.
- Numerical columns are converted into appropriate numeric data types.

7.5 Invalid Value Handling

Invalid dates, negative traffic values, negative rainfall or snowfall, and cloud percentages outside the valid 0–100 range are handled during preprocessing.

7.6 Outlier Detection

The Interquartile Range (IQR) method is used to identify possible outliers in traffic volume.

The IQR is calculated as:

"IQR = Q3 - Q1"

Lower Limit = Q1 − 1.5 × IQR

Upper Limit = Q3 + 1.5 × IQR

The notebook's IQR check on traffic volume reported zero outliers.

8. Exploratory Data Analysis (EDA)

EDA is performed to understand the distribution and relationships in the dataset.

The following analyses and visualizations are included:

1. Traffic volume distribution using a histogram.
2. Temperature distribution using a histogram.
3. Holiday frequency using a bar chart.
4. Average traffic volume by hour using a line graph.
5. Traffic volume by weekday using a bar chart.
6. Traffic volume across weather conditions.
7. Temperature versus traffic volume using a scatter plot.
8. Correlation analysis using a heatmap.

These visualizations help identify traffic patterns and understand relationships between different variables.

9. Ten Meaningful Observations

The following observations were obtained from the notebook analysis:

1. The highest average traffic volume occurs at 4 PM.
2. The lowest average traffic volume occurs at 3 AM.
3. The average traffic volume is approximately 3,260 vehicles per hour.
4. The maximum recorded traffic volume is 7,280 vehicles per hour.
5. The minimum recorded traffic volume is zero.
6. Clouds is the most frequently recorded main weather condition.
7. Average traffic volume varies across weather conditions.
8. Friday is the busiest weekday based on average traffic volume.
9. June is the busiest month based on the analysis.
10. Temperature has a weak positive correlation with traffic volume of approximately 0.132.

These observations help understand traffic behaviour and identify possible patterns.

10. Feature Engineering

Feature engineering is performed to create useful features from existing dataset columns.

The following new features are created:

New Feature| Description
year| Extracted year from date
month| Extracted month
day| Extracted day
hour| Extracted hour
weekday| Name of the weekday
is_weekend| Indicates whether the day is a weekend
is_holiday| Indicates whether the observation is a holiday
temp_celsius| Temperature converted from Kelvin to Celsius
total_precipitation| Combined rainfall and snowfall
has_precipitation| Indicates the presence of precipitation
is_rush_hour| Indicates predefined rush-hour periods
time_of_day| Categorizes time into Morning, Afternoon, Evening, and Night

Why Feature Engineering?

Feature engineering helps transform raw data into meaningful features that make traffic patterns easier to analyze.

11. Feature Validation

After creating new features, the following checks are performed:

- Display the updated column names.
- Check missing values.
- Verify data types.
- Check the final dataset shape.
- Display sample records.

12. Original vs Final Dataset

Description| Original| Final
Rows| 48,204| 48,177
Columns| 9| 21

The comparison shows that 27 records were removed during cleaning and 12 additional features were created.

13. Final Dataset Export

The processed dataset is saved as a CSV file using:

"df_fe.to_csv("processed_traffic_data.csv", index=False)"

The "index=False" parameter prevents Pandas from saving the DataFrame index as an additional column.

14. Key Python Functions Used

Function| Purpose
"read_csv()"| Reads CSV files
"isnull()"| Identifies missing values
"sum()"| Calculates totals
"fillna()"| Fills missing values
"median()"| Calculates the median
"duplicated()"| Finds duplicate records
"drop_duplicates()"| Removes duplicate records
"to_datetime()"| Converts values into datetime format
"to_numeric()"| Converts values into numeric format
"groupby()"| Groups data for analysis
"mean()"| Calculates average
"max()"| Finds maximum value
"min()"| Finds minimum value
"corr()"| Calculates correlation
"quantile()"| Calculates quartiles
"plot()"| Creates visualizations
"copy()"| Creates a separate DataFrame
"to_csv()"| Saves processed data

15. Conclusion

This project demonstrates the use of Exploratory Data Analysis and Feature Engineering to understand Metro Interstate Traffic Volume data.

The dataset was inspected, cleaned, and analyzed using Python libraries. Missing values and duplicate records were handled, and visualizations were created to identify important traffic patterns.

New features were generated from date, time, and weather information to improve the usefulness of the dataset.

The final processed dataset provides a better structure for understanding traffic behaviour and can be used for further data analysis and future traffic prediction studies.

---

Project completed as part of Milestone 2 – Exploratory Data Analysis and Feature Engineering.
