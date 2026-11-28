# Student Performance Analysis Dashboard

An end-to-end data analytics project developed using Excel, MySQL, Power Query and Power BI to analyse student academic performance, attendance, study habits, and factors associated with examination scores.
An interactive Power BI dashboard analyzing 6,607 student records to explore academic performance patterns, attendance, study habits, and related factors using Excel, SQL, Power Query and DAX.

## Business Objective

Analyse student performance patterns, compare examination scores across different student groups, and examine the relationships between academic performance and factors such as attendance, study hours, previous scores, tutoring sessions, family income, and motivation to support data-driven academic insights.

## Dashboard Sections

### 1. Overview

Provides a consolidated view of student performance through key performance indicators, examination score distribution, and comparisons across gender and school type.

<img width="992" height="603" alt="Student Performance Analysis Overview" src="https://github.com/bandapallijoshnasree71/Student_performance_Analysis/blob/main/Student_Performance_Analysis.png?raw=true" />

### 2. Performance Analysis

Explores student examination performance through score distribution, performance categories, and comparative analysis to understand the overall academic performance patterns within the dataset.

<!-- Add your Performance dashboard screenshot here, if applicable -->

### 3. Factor Impact Analysis

Examines the correlation between examination scores and selected numerical factors, including attendance, hours studied, previous scores, tutoring sessions and sleep hours, to identify the strongest linear associations.

<!-- Add your Factor Impact dashboard screenshot here, if applicable -->

### 4. Trends & Insights

Provides analytical perspectives on student performance patterns across relevant categories and factors, helping identify areas for further investigation.

<!-- Add your Trends dashboard screenshot here, if applicable -->

### 5. Insights & Key Takeaways

Highlights important analytical findings from the dataset, including performance patterns, comparisons and factors showing stronger or weaker associations with examination scores.

<!-- Add your Insights / Key Takeaways dashboard screenshot here, if applicable -->

## Key Performance Indicators

* Total Students
* Average Exam Score
* Pass Rate
* Highest Exam Score

## Key Findings

* Analysed 6,607 student records.
* Recorded an overall average examination score of 67.24.
* Calculated a pass rate of 98.97% using a project-defined threshold of 60.
* Attendance showed the strongest positive correlation with Exam Score among the five numerical factors analysed, with a correlation coefficient of approximately 0.58.
* Hours Studied showed a positive correlation of approximately 0.45.
* Previous Scores and Tutoring Sessions showed weaker positive correlations.
* Sleep Hours showed almost no linear correlation with Exam Score.

## Dataset

The project uses the Student Performance Factors dataset.

* 6,607 student records
* 20 columns
* Includes attendance, study hours, previous scores, sleep hours, tutoring sessions, family income, motivation, school type, and examination scores.

## Project Workflow

1. Inspected the dataset and performed initial data quality checks using Excel.
2. Identified missing values, duplicate records, and unusual numerical values.
3. Cleaned and transformed the data using Power Query.
4. Replaced missing categorical values with "Unknown" and standardized data types.
5. Imported the dataset into MySQL and created cleaned SQL views.
6. Connected the prepared dataset to Power BI.
7. Created DAX measures and calculated columns for KPIs and analytical categories.
8. Developed interactive visualizations, slicers, and report navigation.
9. Conducted correlation analysis to examine relationships between selected numerical factors and Exam Score.
10. Interpreted analytical findings and presented them through an interactive dashboard.

## Tools and Skills

* Microsoft Excel
* MySQL
* SQL
* Power Query
* Microsoft Power BI
* DAX
* Data Cleaning
* Data Quality Assessment
* Exploratory Data Analysis
* KPI Development
* Data Visualization
* Correlation Analysis
* Dashboard Design
* Analytical Interpretation

## Project File

Download `Student_Performance_Analysis.pbix` and open it using Microsoft Power BI Desktop.

## Analytical Notes

* Pass Rate is calculated using an examination score threshold of 60, defined for this project.
* Performance categories are analytical classifications defined within the project and are not official academic grading standards.
* Correlation indicates association and does not establish causation.
* An examination score of 101 was retained and flagged for investigation.
* The measurement period for Hours Studied was not specified in the source dataset.

## Project Status

Completed — data preparation, SQL-based data processing, KPI development, dashboard design, interactive filtering and analytical findings have been completed.

## Author

**Joshna Sree**
