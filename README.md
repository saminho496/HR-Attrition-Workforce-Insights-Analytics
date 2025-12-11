# HR-Attrition-Workforce-Insights-Analytics
A Complete End-to-End Data Visualization & Analytics Project using Python, Power Query, Excel & Power BI

🚀 Project Overview

This project demonstrates a full analytics pipeline designed for a Data Visualization / BI role.
It covers everything IQIGAI.ai looks for:

Python → Data cleaning, preprocessing, feature engineering

Advanced Excel → Pivot tables, formulas, early exploration

Power Query → ETL, merging, transformations, shaping data

Power BI → KPIs, dashboards, data storytelling

The goal is to uncover why employees leave (attrition) and present actionable insights through dashboards.

📂 Repository Structure
HR-Attrition-Analytics/
│
├── data/
│   ├── HR_attrition_raw.csv
│
├── notebooks/
│   └── exploratory_analysis.ipynb   (to be added)
│
├── scripts/
│   └── data_cleaning.py
│
├── outputs/
│   ├── HR_attrition_cleaned.xlsx
│   └── plots/
│       ├── attrition_by_department.png
│       └── age_distribution.png
│
├── dashboards/
│   └── HR_Attrition.pbix   (to be added)
│
└── README.md

🧠 Business Problem

Employee attrition directly impacts:

Hiring costs

Department productivity

Organizational stability

This project identifies patterns, high-risk employee groups, and drivers of attrition, enabling HR teams to make informed decisions.

🛠️ Tech Stack
Component	Tools Used
Programming	Python (Pandas, NumPy, Matplotlib)
Data Processing	Power Query, Excel
Visualization	Power BI
Analytics	Excel Pivots, Python EDA
Data	Synthetic HR dataset (generated for modeling & visualization)
🔧 Step-by-Step Workflow
1️⃣ Data Generation & Cleaning (Python)

Performed using data_cleaning.py:

Handle missing values

Convert dates, extract HireYear

Feature engineering:

AgeGroup

OverTime_Flag

TenureYears

Output saved to HR_attrition_cleaned.xlsx

2️⃣ Excel Analysis (Advanced Excel)

Before Power BI, the data is further explored using:

Pivot tables (Attrition by Dept, Salary by Role)

Dynamic formulas:

XLOOKUP

INDEX-MATCH

Conditional formatting

Trend calculations

3️⃣ Power Query ETL

In Power BI / Excel Power Query:

Import cleaned Excel

Unpivot categorical columns (if needed)

Data type fixes (important for DAX)

Remove duplicates, filter errors

Create custom columns such as:

TenureCategory = if [TenureYears] < 2 then "New" else "Experienced"

4️⃣ Power BI Dashboard

Key dashboard elements:

📌 KPIs

Total Employees

Attrition Count

Attrition Rate

Avg Salary

Avg Tenure

📊 Visuals

Attrition by Department

Attrition by Age Group

Salary Distribution

OverTime vs Attrition

Tenure vs Attrition Trend

Performance Rating Impact

Forecast: Expected Attrition Next 6 Months

📈 Insights & Findings (Sample)

Employees with low job satisfaction show higher attrition probability

Departments like Sales and R&D have higher churn

OverTime strongly correlates with attrition

Employees with less than 2 years in the company leave more frequently

🧩 What This Project Demonstrates

✔ End-to-end BI workflow
✔ Data cleaning + feature engineering skills
✔ Understanding of HR analytics
✔ Dashboard development capability
✔ Modern data stack: Python → Excel → Power Query → Power BI
✔ Business storytelling

📁 How to Run the Project
1️⃣ Clone the repository
git clone https://github.com/yourusername/HR-Attrition-Analytics.git

2️⃣ Run the Python cleaning script
python scripts/data_cleaning.py

3️⃣ Open HR_attrition_cleaned.xlsx in Excel or Power BI
4️⃣ Build visuals in Power BI

Use the cleaned dataset to create your dashboard.

🎯 Future Enhancements

Add a Machine Learning model to predict attrition (Logistic Regression / Random Forest)

Integrate DAX measures for deeper insights

Build an HR Analytics Web App using Streamlit

Automate ETL using Power Automate

