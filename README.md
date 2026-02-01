# SQL Data Analysis – Healthcare Dataset

![SQL](https://img.shields.io/badge/Language-SQL-yellow)
![MySQL](https://img.shields.io/badge/Workbench-MySQL-green)

## Overview
This project performs comprehensive **SQL-based data analysis** on a healthcare dataset to derive insights related to patient demographics, medical conditions, treatments, financial metrics, and hospital performance. The analysis supports data-driven decision-making for healthcare management and operational efficiency.

📊 **Dataset Source (Kaggle):**  
https://www.kaggle.com/datasets/prasad22/healthcare-dataset

---

## Project Objectives
- Explore and understand patient demographics and healthcare records  
- Analyze medical conditions, medications, and treatment patterns  
- Evaluate hospital performance and insurance provider trends  
- Perform financial and hospitalization duration analysis  
- Create patient risk categorization for better clinical assessment  
- Use SQL queries and stored procedures to extract actionable insights  

---

## Scope of Analysis
The project covers the complete SQL data analysis lifecycle:
- Data exploration and validation  
- Descriptive and aggregative analysis  
- Financial and operational metrics evaluation  
- Year-wise and category-based trend analysis  
- Stored procedure creation for advanced logic  

All analysis is performed using **MySQL Workbench**.

---

## Key Analysis Areas

### 1. Data Overview & Basic Statistics
- Total number of patient records  
- Maximum and average patient age  
- Age-based demographic distribution  

### 2. Medical Conditions & Medications
- Most common medical conditions  
- Medications prescribed for specific conditions  
- Frequency analysis of treatments  

### 3. Insurance Providers & Hospitals
- Patient distribution across insurance providers  
- Hospital-wise patient admission frequency  
- Insights into healthcare service utilization  

### 4. Financial Analysis & Hospitalization Duration
- Average billing amount by medical condition  
- Total billing and length of hospital stay by hospital  
- Cost patterns and hospital efficiency analysis  

### 5. Blood Type Analysis & Donation Matching
- Distribution of blood types among patients  
- Age-group and blood-type correlations  
- Stored procedure **`Blood_Matcher`** to identify potential donors and recipients based on:
  - Blood type compatibility  
  - Age criteria  
  - Hospital affiliation or non-affiliation  

### 6. Yearly Admissions & Insurance Analysis
- Hospitals with admissions in specific years (2024 & 2025)  
- Billing trends across different insurance providers  
- Identification of disparities in billing practices  

### 7. Patient Risk Categorization
- Patients classified into **High**, **Medium**, and **Low** risk categories  
- Categorization based on medical conditions and test results  
- Enables faster assessment and follow-up prioritization  

---

## Dataset Column Description

1. **Name** – Patient’s name  
2. **Age** – Patient’s age at the time of admission  
3. **Gender** – Male or Female  
4. **Blood Type** – Patient’s blood group (e.g., A+, O-)  
5. **Medical Condition** – Primary diagnosis (e.g., Diabetes, Hypertension)  
6. **Date of Admission** – Admission date  
7. **Doctor** – Attending doctor’s name  
8. **Hospital** – Hospital where the patient was admitted  
9. **Insurance Provider** – Insurance company covering the patient  
10. **Billing Amount** – Total billed amount for treatment  
11. **Room Number** – Hospital room assigned  
12. **Admission Type** – Emergency, Elective, or Urgent  
13. **Discharge Date** – Date of discharge  
14. **Medication** – Medication administered or prescribed  
15. **Test Results** – Medical test outcome (Normal, Abnormal, Inconclusive)  

---

## Business Impact
- Supports better **resource allocation** across hospitals  
- Helps analyze **cost drivers** and insurance billing patterns  
- Assists in identifying **high-risk patients** for timely intervention  
- Improves understanding of **treatment and medication trends**  

---

## Tools & Technologies
- SQL  
- MySQL Workbench  
- Relational Database Analysis  
- Stored Procedures  

---

## Use Case
This project demonstrates practical SQL skills applicable to:
- Healthcare data analysis  
- Hospital operations and financial analysis  
- Insurance and billing trend evaluation  
- Patient risk assessment and reporting  

---

## Author
Sarinah
