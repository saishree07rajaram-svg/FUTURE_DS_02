# Customer Churn & Retention Analysis

## Project Overview
This project focuses on analysing customer churn and retention using the Telco Customer Churn dataset. The main objective is to identify customer churn patterns, understand customer behaviour, calculate important retention metrics, and present meaningful business insights through an interactive Power BI dashboard.

Python was used for data cleaning and exploratory data analysis, while Microsoft Power BI was used for dashboard development and visualisation.

## Objectives
- Clean and preprocess the customer dataset.
- Analyse customer churn patterns.
- Identify customer characteristics associated with churn.
- Calculate churn rate and retention rate.
- Analyse customer tenure and monthly charges.
- Develop an interactive Power BI dashboard.
- Generate insights to support customer retention strategies.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Jupyter Notebook | Executing Python analysis |
| Pandas | Data cleaning and manipulation |
| Matplotlib | Data visualisation |
| Seaborn | Exploratory data visualisation |
| Microsoft Power BI | Interactive dashboard creation |

## Dataset
**Dataset:** Telco Customer Churn Dataset

The dataset contains customer information, including:
- Customer ID
- Gender
- Senior Citizen
- Dependents
- Tenure
- Contract Type
- Internet Service
- Payment Method
- Monthly Charges
- Total Charges
- Churn Status

Each row represents an individual customer record.

## Project Workflow

### 1. Data Collection
Imported the Telco Customer Churn dataset in CSV format.

### 2. Data Cleaning
- Inspected the dataset.
- Checked for missing values and duplicate records.
- Converted `TotalCharges` into numeric format.
- Handled invalid or missing records.
- Exported the cleaned dataset.

### 3. Exploratory Data Analysis
Analysed customer churn based on:
- Gender
- Contract Type
- Payment Method
- Internet Service
- Customer Tenure
- Monthly Charges

### 4. Retention Analysis
Calculated:
- Total Customers
- Churned Customers
- Retained Customers
- Churn Rate
- Retention Rate
- Average Tenure

### 5. Power BI Dashboard
Developed a four-page interactive dashboard.

**Page 1 – Customer Overview**
- Total Customers
- Churned Customers
- Retained Customers
- Churn Rate
- Customer distribution charts

**Page 2 – Churn Analysis**
- Churn by Contract Type
- Churn by Payment Method
- Churn by Internet Service
- Churn by Gender
- Churn by Tenure

**Page 3 – Customer Retention**
- Retention Rate
- Retained Customers
- Average Tenure
- Retention by Tenure Group
- Retention by Contract Type

**Page 4 – Business Insights**
- Churned Customers by Contract
- Churned Customers by Payment Method
- Churned Customers by Internet Service
- Churned Customers by Tenure Group
- Average Monthly Charges by Contract

## Key Results

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |

The analysis shows that approximately 26.54% of customers are classified as churned, while 73.46% are retained.

## Project Structure

Customer-Churn-Analysis/
│
├── dataset/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── power BI dashboard/
│   └── TASK 2.pbix
│
├── python analysis/
│   ├── Untitled.ipynb
│   ├── cleaned_customer_churn.csv
│   ├── customer_churn_eda.csv
│   ├── customer_lifetime_analysis.csv
│   └── customer_retention_metrics.csv
│
├── report/
│   └── Customer_Churn_Retention_Analysis_Report.pdf
│
└── README.md

## Business Recommendations
- Monitor churn across different contract types.
- Investigate payment methods associated with higher churn.
- Focus on improving the experience of new customers.
- Review service and technical support performance.
- Monitor retention metrics to support business decisions.

## Conclusion
This project demonstrates how Python and Power BI can be used together to analyse customer behaviour and understand churn patterns. The interactive dashboard provides a clear view of customer retention performance and helps identify areas that may require further investigation.


**Project:** Customer Churn & Retention Analysis

**Tools:** Python | Jupyter Notebook | Power BI
