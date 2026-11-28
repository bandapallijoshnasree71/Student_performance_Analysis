# Student Performance Analysis Dashboard

## Project Overview

The Student Performance Analysis Dashboard is an end-to-end data analytics project designed to examine student academic performance and identify patterns associated with examination scores.

The project uses a dataset containing 6,607 student records and explores the relationship between exam scores and factors such as attendance, study hours, previous scores, tutoring sessions, family income, motivation and school type.

The solution combines Excel, Power Query, MySQL and Power BI to transform raw student data into an interactive analytical dashboard.

## Business Objective

The objective is to:
- Evaluate the overall distribution of student examination scores.
- Examine differences in average scores across student groups.
- Analyze attendance, study hours and other factors in relation to exam performance.
- Identify patterns that may help educators investigate areas requiring additional academic support.
- Present key findings through an interactive dashboard.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Excel | Initial data inspection and quality checks |
| Power Query | Data cleaning and transformation |
| MySQL | Data storage, SQL queries and analytical views |
| Power BI | Interactive dashboard development |
| DAX | KPI calculations and calculated columns |

## Project Workflow

### 1. Data Inspection and Quality Assessment
- Examined 6,607 student records across 20 columns.
- Checked missing values, duplicate records and numeric ranges.
- Identified 235 field-level missing values across Teacher Quality, Parental Education Level and Distance from Home.
- Identified one examination score of 101 for further investigation rather than silently modifying the source value.

### 2. Data Cleaning and Transformation
- Used Power Query to handle missing categorical values by replacing nulls with "Unknown".
- Standardized numeric and categorical data types.
- Created data-quality flags for examination scores and study-hour values requiring investigation.
- Prepared the cleaned dataset for analysis.

### 3. SQL Analysis
- Imported the student dataset into MySQL.
- Created cleaned SQL views to standardize missing categorical values.
- Created a reporting view named `student_performance_powerbi`.
- Used SQL to examine student counts, average scores and performance patterns across different categories.

### 4. Power BI Dashboard Development
Developed an interactive dashboard containing:

**Key Performance Indicators**
- Total Students
- Average Exam Score
- Pass Rate
- Highest Exam Score

**Analytical Visualizations**
- Exam Score Distribution
- Average Exam Score by Gender
- Average Exam Score by School Type
- Top Factors Associated with Exam Performance
- Pass Rate by Family Income

**Interactive Features**
- Gender filter
- School Type filter
- Family Income filter
- Motivation Level filter
- Report page navigation

## Key Findings

- **6,607** student records were analyzed.
- The overall average examination score was **67.24**.
- The calculated pass rate was **98.97%**, using an examination score threshold of 60.
- Attendance had the strongest positive correlation with Exam Score (**0.58**) among the five factors examined.
- Hours Studied also showed a positive correlation (**0.45**).
- Previous Scores (**0.18**) and Tutoring Sessions (**0.16**) showed weaker positive correlations.
- Sleep Hours showed an almost negligible linear correlation with Exam Score (**-0.02**).
- Average scores were nearly identical across gender and school type categories.

## Correlation Analysis

| Factor | Correlation with Exam Score |
|---|---:|
| Attendance | 0.581072 |
| Hours Studied | 0.445455 |
| Previous Scores | 0.175079 |
| Tutoring Sessions | 0.156525 |
| Sleep Hours | -0.017020 |

These values represent linear associations, not proof of causation.

## Dashboard Preview

 completed Power BI dashboard is here.

Example:

<img width="992" height="603" alt="Student Performance Analysis Overview" src="https://github.com/bandapallijoshnasree71/Student_performance_Analysis/blob/main/Student_Performance_Analysis.png?raw=true" />

## Important Analytical Notes

- The pass-rate calculation uses a project-defined threshold of Exam Score >= 60. It should not be interpreted as an official institutional grading standard.
- Performance categories (Low, Average, Good and High) are project-defined analytical bands.
- An examination score of 101 was retained and flagged for investigation.
- The measurement period for Hours Studied was not specified in the source dataset.
- Correlation results indicate association and do not establish causal relationships.

## Project Outcome

This project demonstrates an end-to-end analytics workflow, from data quality assessment and transformation to SQL-based data preparation, DAX calculations, interactive visualization and interpretation of analytical findings.

The dashboard provides a consolidated view of student performance patterns and supports further investigation into factors associated with examination outcomes.

## Tools and Skills Demonstrated

Excel | Data Cleaning | Power Query | SQL | MySQL | Power BI | DAX | Data Visualization | Exploratory Data Analysis | Correlation Analysis | KPI Reporting



