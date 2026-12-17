# Healthcare Data Analysis Using Python

## Project Overview

This project focuses on analyzing healthcare data using Python to identify patient trends, medical conditions, admission patterns, insurance distribution, and treatment costs.

The analysis was performed on a dataset containing **55,500 patient records and 15 columns**. The project involved data inspection, data cleaning, preprocessing, exploratory data analysis (EDA), data visualization, and answering business-related questions to generate meaningful insights.

## Dataset Information

- Initial Records: 55,500
- Original Columns: 15
- Final Cleaned Records: 54,966
- Duplicate Records Removed: 534
- Data Period: May 2019 – May 2024
- Additional Features Created: 2

### Dataset Columns

The dataset contains information about:
- Patient Name
- Age and Gender
- Blood Type
- Medical Condition
- Date of Admission
- Doctor and Hospital
- Insurance Provider
- Billing Amount
- Room Number
- Admission Type
- Discharge Date
- Medication
- Test Results

## Tools & Technologies

- Python
- Pandas – Data manipulation and cleaning
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Jupyter Notebook – Analysis environment

## Project Workflow

### 1. Data Loading and Inspection
- Imported the dataset using Pandas.
- Examined the first and last records.
- Checked dataset dimensions, column names, and data types.
- Performed statistical analysis using describe().
- Checked missing values and duplicate records.

### 2. Data Cleaning and Preprocessing
- Identified and removed 534 duplicate records.
- Checked all 15 columns for missing values; none were found.
- Standardized patient names using string operations.
- Identified negative billing amounts and replaced them with the dataset's mean billing amount.
- Converted admission and discharge dates into datetime format.
- Created two additional columns:
  - Length_of_stay: Number of days between admission and discharge.
  - Admission_month: Monthly admission period.

### 3. Exploratory Data Analysis (EDA)

Performed analysis to understand:
- Distribution of patients across medical conditions.
- Patient age distribution.
- Average treatment billing trends.
- Relationship between patient age and billing amount.
- Distribution of patients across insurance providers.

### 4. Data Visualization

Created five visualizations using Matplotlib:
- Bar Chart – Patients by Medical Condition.
- Histogram – Age Distribution.
- Line Chart – Average Monthly Treatment Cost.
- Scatter Plot – Patient Age vs. Billing Amount.
- Pie Chart – Patient Share by Insurance Provider.

### 5. Business-Oriented Ad-Hoc Analysis

**Analysis 1: Emergency Department Capacity Planning**

Analyzed emergency admissions by month to understand admission patterns and support hospital staffing decisions.

**Analysis 2: Identifying High-Cost Patient Groups**

Used the 90th percentile of billing amounts to identify patients with unusually high billing values for further financial review.

**Analysis 3: Emergency Cases Requiring Priority Review**

Identified emergency patients with abnormal test results to help highlight cases that may require further medical review.

## Key Insights & Findings

- **Most Common Medical Condition:** Arthritis, with 9,218 patient records (16.77%).
- **Average Patient Age:** Approximately 51.54 years.
- **Average Billing Amount:** Approximately 25,594.54.
- **Leading Insurance Provider:** Cigna, covering 11,139 patient records (20.27%).
- **Average Length of Stay:** Approximately 15.5 days.
- **High-Billing Patients:** 5,497 records were above the 90th-percentile billing threshold.
- **Emergency Cases:** 6,038 emergency admissions had abnormal test results.

## Business Value

The analysis demonstrates how healthcare data can support:
- Understanding patient demographics and medical condition distribution.
- Monitoring treatment billing patterns.
- Identifying unusually high billing amounts for financial review.
- Understanding emergency admission trends.
- Highlighting emergency cases with abnormal test results for further review.

## Skills Demonstrated

Python, Pandas, NumPy, Data Cleaning, Data Preprocessing, Exploratory Data Analysis (EDA), Data Visualization, Statistical Analysis, Feature Engineering, Business Analysis, Data Interpretation.

## Project Files

- `Healthcare.ipynb` – Jupyter Notebook containing the complete analysis.
- `healthcare_dataset.csv` – Dataset used for analysis.

## Conclusion

This project provided practical experience in working with a large healthcare dataset, performing data cleaning and exploratory analysis, creating visualizations, and translating data into meaningful business insights.

It demonstrates the use of Python-based data analysis techniques to explore healthcare operations and support data-driven decision-making.

---

**Domain:** Healthcare Analytics

**Project Type:** Exploratory Data Analysis (EDA)
