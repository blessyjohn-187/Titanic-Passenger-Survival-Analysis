# Titanic Passenger Survival Analysis

## Project Overview
This project analyses Titanic passenger data using Python and Power BI to identify patterns in passenger survival based on gender, age group, passenger class, and other demographic factors.

The objective is to explore the factors associated with passenger survival and present the findings through an interactive Power BI dashboard.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI
- DAX
- GitHub

## Dataset
- Dataset: Titanic Passenger Dataset
- Total Records: 891 passengers
- Total Features: 15 in the analysed dataset, including the derived age_group column.

## Project Workflow

### 1. Data Loading
- Loaded the Titanic dataset using Seaborn.
- Used Pandas to explore passenger records.

### 2. Data Cleaning
- Identified missing values.
- Filled missing Age values using the median.
- Filled missing Embarked and Embark Town values using the mode.
- Removed the Deck column due to extensive missing values.
- Created an age_group column for age-based analysis.

### 3. Exploratory Data Analysis
Analysed:
- Overall passenger survival rate.
- Survival distribution by gender.
- Survival rate by passenger class.
- Survival rate across age groups.
- Passenger demographics.

### 4. Data Visualization
Created visualizations using Matplotlib and Seaborn to identify patterns in the dataset.

### 5. Power BI Dashboard
Developed an interactive dashboard featuring:
- Total Passengers
- Total Males
- Total Females
- Total Survivors
- Total Deaths
- Overall Survival Rate
- Survival Distribution
- Survival Rate by Gender
- Survival Rate by Passenger Class
- Survival Rate by Age Group

## Key Findings
- Total passengers analysed: 891.
- 342 passengers survived (38.38%).
- 549 passengers did not survive (61.62%).
- Female passengers had a higher survival rate than male passengers.
- First-class passengers had a higher survival rate than second- and third-class passengers.
- Children had a higher survival rate than older age groups in this analysis.

## Project Files
- `Titanic_Passenger_Survival_Analysis.ipynb` – Python analysis notebook.
- `titanic_cleaned.csv` – Cleaned dataset.
- `Titanic_Survival_Analysis.pbix` – Power BI dashboard.
- `dashboard.png` – Dashboard preview.

## Conclusion
This project demonstrates the use of Python for data cleaning and exploratory data analysis, along with Power BI for creating interactive dashboards and communicating insights from data.

## Dataset Source
Seaborn Titanic Dataset: https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv

## Dashboard Preview

![Titanic Dashboard](images/dashboard.png)
