# Healthcare Data Analysis

## Overview
Exploratory data analysis of a healthcare dataset containing 55,500 patient 
records using Python and Pandas. This project examines billing costs, 
admission patterns, recovery times, and age distributions across six major 
medical conditions — with relevance to healthcare operations and resource 
planning.

## Tools Used
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Dataset
Healthcare Dataset — 55,500 patient records, 15 columns including medical 
condition, admission type, billing amount, insurance provider, admission and 
discharge dates, age, and gender.

## Analysis

### 1. Average Billing by Medical Condition
Obesity generated the highest average billing costs, likely reflecting 
complex long-term treatment plans and potential surgical interventions 
such as bariatric surgery.

### 2. Admission Type by Medical Condition
Arthritis had the highest emergency admissions at approximately 3,000 
patients — a surprising finding given it is typically considered a chronic 
manageable condition. Obesity followed closely as the second highest.

### 3. Recovery Days by Medical Condition
Asthma patients had the longest average recovery time at approximately 
16 days — counterintuitive given that asthma is often managed effectively 
with medication. This suggests more severe cases are driving inpatient stays.

### 4. Age Distribution by Medical Condition
Diabetes showed the most consistent distribution across all age groups 
(20–80), with minimal drop-off compared to other conditions. This reflects 
the broad demographic reach of Type 2 diabetes across the adult population.

### 5. Billing by Insurance Provider
Medicare recorded the highest average billing amounts, consistent with its 
coverage of elderly and disabled patients who typically present with more 
complex and costly medical conditions.

## Key Insight
Surface-level data can be misleading without clinical context. Surprising 
findings — like arthritis leading emergency admissions or asthma having 
the longest recovery — highlight the importance of domain knowledge when 
interpreting healthcare analytics. Numbers alone don't tell the full story.

## Author
Chris Frank — MSc IT & Data Analytics, University of the West of Scotland  
github.com/cf1021
