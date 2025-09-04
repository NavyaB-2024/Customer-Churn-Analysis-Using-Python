Customer Churn Analysis (Python Project)

Project Overview:
This project focuses on analyzing a Telecom Customer Churn Dataset using Python.
The main goal is to explore the data, clean it, and uncover insights into why customers leave (churn) versus why they stay.


Tech Stack:
Python (Pandas, NumPy, Matplotlib, Seaborn)
Jupyter Notebook


Dataset Overview:
The dataset contains information about telecom customers, their demographics, account details, and whether they have churned.
Columns include:
1.customerID → Unique identifier for each customer
2.gender → Male or Female
3.SeniorCitizen → Whether the customer is a senior citizen (1 = Yes, 0 = No)
4.Partner → Whether the customer has a partner
5.Dependents → Whether the customer has dependents
6.tenure → Number of months the customer has stayed
7.PhoneService → Whether phone service is active
8.MultipleLines → If the customer has multiple lines
9.InternetService → DSL, Fiber optic, or None
10.OnlineSecurity, OnlineBackup, TechSupport, etc. → Additional services
11.Contract → Month-to-month, One year, Two year
12.PaymentMethod → Electronic check, Credit card, etc.
13.MonthlyCharges → The amount charged per month
14.TotalCharges → Total amount charged
15.Churn → Yes/No (Target column – whether customer left the service)

Project Workflow:

1.Data Loading

Loaded dataset with Pandas.
Previewed first few rows using .head() and .tail().

2.Data Inspection

Checked column info with .info().
Identified missing values using .isna().sum().
Found hidden missing values (blank strings " " in TotalCharges).

3.Data Cleaning

Converted TotalCharges from object → numeric.
Replaced blank values with 0.
Handled duplicates and ensured correct data types.
Exploratory Data Analysis (EDA)
Visualized churn distribution.
Analyzed tenure vs churn (shorter tenure → higher churn).
Checked contract type → month-to-month customers churned more.
Payment method analysis → electronic check users had higher churn.
Service analysis → customers with fiber optic internet showed higher churn.

Key Insights:
*Month-to-month customers are much more likely to churn compared to yearly contract holders.
*Electronic check payments are strongly associated with higher churn.
*Fiber optic users have higher churn compared to DSL users.
*Customers with short tenure are at the highest risk of leaving.
*Loyal, long-tenure customers rarely churn.
