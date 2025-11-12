# Customer Churn Analysis Dashboard

## Overview  
This project analyzes **customer churn behavior** using **bank customer data** to identify the key factors influencing customer retention and attrition.  
The **Power BI dashboard** provides insights into customer demographics, account balance, product usage, credit score, and activity status, helping businesses reduce churn and improve customer engagement.

---

## Tools & Technologies  

| Category | Tools Used |
|-----------|-------------|
| **Visualization** | Power BI |
| **Data Transformation** | Power Query Editor |
| **Calculations** | DAX (Data Analysis Expressions) |
| **Data Source** | Bank Customer Dataset (CSV / Excel) |

---

## Project Objectives  
- Measure the **overall churn rate** and track customer retention trends.  
- Identify **demographic and behavioral factors** influencing churn.  
- Analyze **churn by country, product type, age group, credit score, and account balance**.  
- Provide actionable insights to guide **customer retention strategies**.

---

## Data Preparation  
Performed data transformation and modeling using **Power Query**:  
- Cleaned and standardized customer data (gender, country, and product categories).  
- Created custom columns and measures:  
  - `Churn Rate`  
  - `Customer Activity Status (Active / Dormant)`  
  - `Credit Score Group` (<=400, 401–500, etc.)  
  - `Account Balance Range`  
- Ensured consistent data types and established relationships across tables.

---

## Key DAX Measures  
- **Number of Customer** = DISTINCTCOUNT('Customer Data'[customer_id]) 
- **Churned Customers** = CALCULATE(COUNT('Customer Data'[churn_status]),'Customer Data'[churn_status] = "churned") 
- **Churn Rate (%)** = [Churned Customers] / [Total Customers]
- **Active Customers** and **Dormant Customers** using filter conditions  
- **Average Balance**, **Average Credit Score**, and **Age Group Distribution**

---

## Dashboard Design  
**Tool:** Power BI  

### Key Visuals:  
- KPI Cards – Total Customers, Churn Rate
- Donut Chart – Credit Card usage
- Bar Charts – Customers by Country, gender and activity status  
![Customer Churn Dashboard](/customer_churn_dashboard.pdf)

---

## Results & Insights  
- **Overall Churn Rate:** 20.4% among 10K customers.  
- **Customer Activity:** ~70% active and 30% dormant customers.  
- **By Product Type:** Most customers use **Product 1** and **Product 2**; churn is higher among Product 1 users.  
- **Age Factor:** Overall churn rate is higher at 56.2% for middle aged customer between 51-60 years
- **Credit Score:** Churn rate is low for high credit score customers     

---