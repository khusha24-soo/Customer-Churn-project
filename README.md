# Customer-Churn-project
End-to-end Customer Churn Data Analytics project using Python and SQL (sqlite3, pandas, numpy, matplotlib, seaborn) — covering database connection, data cleaning, feature engineering, EDA, visualization, and business insights.
# 📊 Customer Churn Data Analytics | Python & SQL
 
## 📌 Project Overview
 
Customer churn is a major challenge for businesses, as retaining
existing customers is essential for sustainable growth.
 
This project focuses on analyzing customer data to understand
churn patterns, identify potential factors influencing customer
retention, and generate meaningful business insights.
 
The project demonstrates an end-to-end data analytics workflow
using Python and SQL, including data extraction, data cleaning,
feature engineering, exploratory data analysis (EDA), and
data visualization.
 
---
 
## 🎯 Project Objectives
 
- Analyze customer data to identify churn patterns.
- Understand customer behavior and retention trends.
- Identify potential factors associated with customer churn.
- Perform data cleaning and feature engineering.
- Conduct exploratory data analysis using Python and SQL.
- Visualize key trends through meaningful charts.
- Generate data-driven insights to support business decisions.
 
---
 
## 🛠️ Tech Stack
 
| Category | Technologies |
|----------|-------------|
| Programming Language | Python |
| Database | SQLite |
| SQL Integration | sqlite3 |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |
| Presentation | PowerPoint |
 
---
 
## 🔄 Project Workflow
 
### 1. Data Extraction & SQL Integration
 
- Established a connection between Python and SQLite.
- Executed SQL queries to retrieve customer information.
- Imported database records into Pandas DataFrames.
- Explored the dataset structure and available attributes.
 
### 2. Data Cleaning & Preprocessing
 
- Identified and handled missing values.
- Checked for duplicate records.
- Corrected inconsistent data types.
- Renamed columns for better readability.
- Performed data quality checks to improve consistency.
 
### 3. Feature Engineering
 
- Created calculated columns for analysis.
- Transformed existing attributes into useful features.
- Filtered and categorized customer records.
- Prepared structured datasets for exploratory analysis.
 
### 4. Exploratory Data Analysis (EDA)
 
Performed exploratory analysis to investigate customer
behavior and churn patterns.
 
Key analytical activities included:
 
- Descriptive statistical analysis.
- Customer segmentation.
- GroupBy operations and aggregations.
- Pivot table analysis.
- SQL-based data exploration.
- Comparison of churned and retained customers.
 
### 5. Data Visualization
 
Used Matplotlib and Seaborn to create visualizations
for understanding customer churn patterns.
 
Visualization techniques included:
 
- Bar charts
- Count plots
- Histograms
- Box plots
- Correlation heatmaps
 
These visualizations help communicate analytical
findings clearly and effectively.
 
### 6. Business Insights & Recommendations
 
The final stage focuses on translating analytical
findings into meaningful business insights.
 
The analysis aims to support:
 
- Understanding customer churn behavior.
- Identifying customer segments associated with churn.
- Recognizing potential retention challenges.
- Developing data-driven customer retention strategies.
 
---
 
## 📊 Key Analysis Areas
 
The project explores the following business questions:
 
1. What proportion of customers have churned?
2. Which customer segments experience higher churn?
3. What customer characteristics are associated with churn?
4. How do customer behaviors differ between churned
   and retained customers?
5. What insights can help businesses improve retention?
 
---
 
## 📈 Key Findings
 
This section summarizes the major findings obtained
from exploratory data analysis.
 
- **Churn Distribution:** Observed an overall churn rate of 28.57% (~28.6%) and a retention rate of  meaning roughly 28–29 out of every 100 users leave while 71–72 stay.
- 
- **Customer Segmentation:**Users were segmented by Churn Risk Score into Low Risk (score < 50), Medium Risk (50–70), and High Risk (≥ 70) as well as by Plan Type (Basic, Standard, and Premium) to track revenue impact and prioritize retention efforts.
  
- **Churn Factors:**
 1. Support Escalations: Around 20% of users escalated complaints (with an average of 0.333 complaints per user), closely aligning with the ~28.6% churn rate and indicating unresolved service issues as a key driver 
2. Plan Type & Value: Analyzing churn across subscription tiers, Monthly Charges, and Customer Lifetime Value (LTV) highlighted where the highest revenue loss occurs

- **Business Recommendations:** 
1. Prioritize High-Value Retention: Build a priority outreach list starting with High-Risk users, ordered by plan tier (Premium → Standard → Basic), LTV, and Monthly Charges 

2. Proactive Support Outreach: Review complaint histories and reach out to at-risk customers via email, SMS, or calls to resolve issues before they escalate and cancel 

3. Collaborate with Growth & Product Teams: Share the prioritized cohorts to improve customer service, content/feature offerings, and pricing roadmaps (especially for Basic plan users) 

 
------
 
## 🚀 How to Run the Project
 
### Step 1: Clone the Repository
 
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```
 
### Step 2: Navigate to the Project Directory
 
```bash
cd YOUR_REPOSITORY
```
 
### Step 3: Install Required Libraries
 
```bash
pip install pandas numpy matplotlib seaborn jupyter
```
 
### Step 4: Prepare the Dataset
 
Download the required dataset and SQLite database
from the repository resources.
 
Ensure that the database path in the notebook matches
the location of your database file.
 
### Step 5: Run the Jupyter Notebook
 
```bash
jupyter notebook
```
 
Open the project notebook and execute the cells
sequentially to reproduce the analysis.
 
---
 
## 💡 Skills Demonstrated
 
- Python Programming
- SQL Querying
- SQLite Database Integration
- Data Cleaning & Preprocessing
- Feature Engineering
- Exploratory Data Analysis
- Data Visualization
- Analytical Problem-Solving
- Business Insight Generation
- Data Storytelling
 
---
 

Ma
