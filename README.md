Customer Churn Retention Analytics

Python | Pandas | Matplotlib | Seaborn | Exploratory Data Analysis

1. Project Overview

Customer Churn Retention Analytics is a Python-based data analysis project focused on understanding customer churn behaviour, identifying potential churn risks, and exploring factors that influence customer retention.

The project uses three interconnected datasets containing customer information, subscription details, and customer support records. The data is imported, inspected, cleaned, and analysed using Python in JupyterLab.

Various Key Performance Indicators (KPIs) and statistical visualizations have been developed using Matplotlib and Seaborn to identify patterns, distributions, relationships, and trends within customer data.

The primary objective is to transform raw customer data into meaningful analytical insights that can help businesses better understand customer behaviour and make informed customer retention decisions.

2. Project Objectives

- Analyse customer churn distribution and identify churn patterns.
- Examine customer churn risk and churn scores.
- Understand monthly customer churn trends.
- Analyse churn behaviour across different subscription plans and geographical states.
- Explore customer lifetime value (CLTV) distribution.
- Examine relationships between monthly charges, customer tenure, and lifetime value.
- Identify patterns in customer subscription and support information.
- Calculate relevant analytical KPIs.
- Develop meaningful statistical visualizations to communicate findings.

3. Dataset Description

The project uses three Excel datasets containing different aspects of customer information.

Dataset| Description
db_customer.xlsx| Customer demographic and geographical information, including customer ID, name, country, state, gender, date of birth, and interests.
db_subscription.xlsx| Customer subscription information, including subscription start date, subscription type, renewal date, plan type, contract type, cancellation details, and monthly charges.
db_support.xlsx| Customer support information, including complaint dates, escalation status, churn scores, and customer feedback.

These datasets are used together to perform customer churn and retention analysis.

4. Tools and Technologies Used

Python: Primary programming language used for data analysis.

Pandas: Used for importing, inspecting, cleaning, manipulating, and analysing datasets.

Matplotlib: Used to create analytical charts and statistical visualizations.

Seaborn: Used for advanced statistical visualizations, distribution analysis, and relationship analysis.

JupyterLab: Development environment used to execute Python code, perform exploratory data analysis, and document the analytical workflow.

Microsoft Excel: Used for storing and managing the original datasets.

GitHub: Used for project documentation, version control, and portfolio presentation.

5. Project Workflow

The project follows a structured data analysis workflow:

1. Data Importing: Imported the three Excel datasets into the JupyterLab environment using Pandas.
2. Data Inspection: Examined dataset structures, column names, data types, and records.
3. Data Cleaning: Identified and addressed missing values, inconsistent entries, and data quality issues.
4. Data Preprocessing: Prepared the datasets for further analysis and performed necessary transformations.
5. Exploratory Data Analysis (EDA): Explored customer demographics, subscription information, support records, and churn-related variables.
6. KPI Analysis: Calculated relevant customer churn, risk, and retention-related analytical metrics.
7. Data Visualization: Created different statistical and analytical charts using Matplotlib and Seaborn.
8. Insights and Interpretation: Examined the visualizations to understand customer behaviour, churn patterns, and relationships between important variables.

6. Key Performance Indicators (KPIs)

The project includes analytical KPI calculations and measures related to:

- Customer Churn Distribution
- Customer Churn Risk Distribution
- Monthly Churn Analysis
- Customer Lifetime Value (CLTV)
- Customer Churn Score
- Customer Tenure
- Monthly Charges
- Subscription Plan Analysis
- Customer Retention and Churn Behaviour

These metrics help examine customer behaviour and understand different aspects of customer churn.

7. Data Visualization and Exploratory Analysis

A total of 14 visualizations have been created using Matplotlib and Seaborn.

The visualizations are stored in the "visualizations/" folder.

Matplotlib Visualizations

1. Customer Churn Distribution – Pie Chart: Represents the distribution of customers across churn categories.
2. Customer Churn Risk Distribution – Bar Chart: Examines the distribution of customer churn risk.
3. Monthly Churn Analysis – Line Plot: Analyses monthly churn patterns over time.
4. Churn by Plan Type – Bar Chart: Compares customer churn across different subscription plans.
5. Churn by States – Bar Chart: Examines geographical variations in customer churn.
6. Customer Lifetime Value Distribution – Histogram: Displays the distribution of customer lifetime value.
7. Monthly Charges vs Customer Lifetime Value – Scatter Plot: Explores the relationship between monthly charges and customer lifetime value.

Seaborn Visualizations

8. Monthly Charges Distribution by Plan – Violin Plot: Compares the distribution of monthly charges across subscription plans.
9. Customer Tenure by Churn Status – Box Plot: Examines customer tenure across churn categories.
10. Churn Score Distribution – KDE Plot: Visualizes the distribution and density of customer churn scores.
11. Tenure vs Monthly Charges – LM Plot: Examines the relationship and regression trend between customer tenure and monthly charges.
12. Correlation Matrix – Heatmap: Displays correlations between selected numerical variables.
13. Pair Plot: Explores pairwise relationships between selected numerical variables.
14. Categorical Analysis – Cat Plot: Examines relationships and distributions involving categorical variables.

8. Key Analytical Areas

The project explores the following business-related analytical areas:

- Customer churn and retention patterns.
- Subscription plan-wise churn behaviour.
- Geographical customer churn distribution.
- Monthly churn trends.
- Customer lifetime value analysis.
- Customer tenure and monthly charge relationships.
- Customer churn score and risk distribution.
- Relationships between numerical customer variables.
- Customer support and escalation-related information.

9. Repository Structure

The GitHub repository is organized as follows:

Customer-Churn-Retention-Analytics/
│
├── visualizations/
│   ├── Catplot.png
│   ├── Churn_By_Plan_Type_Analysis.png
│   ├── Churn_By_States.png
│   ├── Churn_Score_Distribution.png
│   ├── CusTenureByChurnStatus.png
│   ├── Customer_Churn_Distribution.png
│   ├── Customer_Churn_Risk_Distribution.png
│   ├── Customer_Lifetime_Value_Distribution.png
│   ├── Heatmap_Correlation_matrix.png
│   ├── MonthlyChargesDistributionByPlan.png
│   ├── MonthlyChargesVsCusLifetimevalue.png
│   ├── Monthly_Churn_Analysis.png
│   ├── Pairplot.png
│   └── TenureVsMonthlyCharges.png
│
├── Churn_Analysis_Python.ipynb
│
├── db_customer.xlsx
├── db_subscription.xlsx
├── db_support.xlsx
│
├── Customer Churn Retention Analytics Project Report.docx
│
└── README.md

10. How to Run the Project

Follow these steps to run the project on your local system.

Step 1: Clone the Repository

git clone https://github.com/Chanchal-Analytics/Customer-Churn-Retention-Analytics.git

Step 2: Navigate to the Project Directory

cd Customer-Churn-Retention-Analytics

Step 3: Install Required Libraries

pip install pandas numpy matplotlib seaborn openpyxl jupyterlab

Step 4: Launch JupyterLab

jupyter lab

Step 5: Open the Notebook

Open "Churn_Analysis_Python.ipynb" in JupyterLab and execute the cells sequentially.

Make sure the three Excel dataset files are available in the same directory as the notebook, or update the file paths in the code accordingly.

11. Project Deliverables

The repository contains the following project deliverables:

- Three original Excel dataset files.
- Python Jupyter Notebook containing the complete analytical workflow.
- Fourteen exported Matplotlib and Seaborn visualizations.
- Detailed project report: "Customer Churn Retention Analytics Project Report.docx".
- README documentation describing the project and its methodology.

12. Project Scope and Limitations

This project focuses on Python-based data cleaning, exploratory data analysis, KPI calculations, and statistical visualization.

The current version does not include SQL database development or Power BI dashboard development. The analytical workflow and visualizations have been developed entirely using Python libraries in JupyterLab.

13. Conclusion

Customer Churn Retention Analytics demonstrates the practical application of Python in analysing customer data and understanding churn-related behaviour.

Through data cleaning, preprocessing, KPI calculations, exploratory data analysis, and statistical visualization, the project explores different dimensions of customer churn, subscription patterns, customer lifetime value, and retention-related variables.

The project showcases practical skills in Pandas, Matplotlib, Seaborn, data analysis, statistical visualization, and analytical problem-solving.

---

Developed by: Chanchal Analytics

Project Name: Customer Churn Retention Analytics

GitHub Repository: https://github.com/Chanchal-Analytics/Customer-Churn-Retention-Analytics
