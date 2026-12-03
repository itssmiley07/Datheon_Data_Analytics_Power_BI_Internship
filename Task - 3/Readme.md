# Telecom Customer Churn & Retention Analysis

## Project Overview

This project focuses on analyzing customer churn and retention behavior in the telecommunications industry using the IBM Telco Customer Churn dataset.

The main objective is to identify customer segments with high churn rates, understand the factors influencing customer cancellations, analyze retention patterns, and provide actionable business recommendations to improve customer retention.

Python is used for data cleaning, exploratory data analysis, statistical analysis, and visualization. Power BI is used to develop an interactive customer churn dashboard.

## Project Objectives

- Calculate the overall customer churn rate.
- Analyze customer retention patterns.
- Identify high-risk customer segments.
- Study the relationship between customer tenure and churn.
- Analyze churn across different contract types.
- Evaluate the impact of payment methods on customer churn.
- Analyze monthly charges and internet service categories.
- Develop cohort retention visualizations.
- Provide strategic recommendations to reduce customer churn.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook
- Microsoft Power BI
- DAX
- Git and GitHub

## Dataset

**Dataset:** IBM Telco Customer Churn

**Source:** [Telco Customer Churn Dataset](https://www.datheon.in/datasets/telco_customer_churn.csv)

The dataset contains customer information such as:

- Customer ID
- Gender and senior citizen status
- Partner and dependent information
- Customer tenure
- Internet and phone services
- Contract type
- Payment method
- Monthly charges
- Total charges
- Churn status

The dataset contains 7,043 customer records and 21 columns.

## Data Cleaning & Preprocessing

The following preprocessing operations are performed:

- Checking missing values.
- Identifying duplicate records.
- Converting `TotalCharges` into numeric format.
- Handling blank values in `TotalCharges`.
- Checking data types.
- Creating a numerical churn indicator.
- Creating customer tenure groups.
- Creating monthly charge categories.
- Preparing data for analysis and visualization.

## Exploratory Data Analysis

The project analyzes customer churn across multiple dimensions.

### 1. Overall Churn Analysis
- Total customers
- Churned customers
- Retained customers
- Overall churn rate
- Overall retention rate

### 2. Tenure Analysis
- Customer tenure distribution
- Churn across tenure groups
- Retention patterns across different tenure categories

### 3. Contract Analysis
- Month-to-month contracts
- One-year contracts
- Two-year contracts
- Churn comparison across contract types

### 4. Payment Method Analysis
- Electronic check
- Mailed check
- Bank transfer (automatic)
- Credit card (automatic)

### 5. Internet Service Analysis
- DSL customers
- Fiber optic customers
- Customers without internet service

### 6. Customer Risk Analysis
- Fiber optic customers without technical support
- Month-to-month customers
- Customers with high monthly charges
- High-risk customer segment combinations

## Key Findings

The initial dataset analysis produced the following findings:

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Overall Churn Rate | 26.54% |
| Retention Rate | 73.46% |

### Important Business Insights

1. **New customers are at higher risk:** Customers with 0–12 months of tenure have a churn rate of approximately 47.44%.

2. **Contract type matters:** Month-to-month customers have a churn rate of approximately 42.71%, compared with 2.83% for two-year contract customers.

3. **Payment method is associated with churn:** Electronic check customers have a churn rate of approximately 45.29%.

4. **Fiber optic customers show higher churn:** The Fiber Optic segment has a churn rate of approximately 41.89%.

5. **Technical support is important:** Fiber optic customers without technical support have a churn rate of approximately 49.37%.

These are historical segment-level findings, not proof that any individual customer will churn.

## Cohort Retention Analysis

Customers are grouped into tenure-based cohorts:

- 0–12 months
- 13–24 months
- 25–36 months
- 37–48 months
- 49–60 months
- 61–72 months

A cohort retention matrix is created to compare churn and retention across tenure groups.

**Note:** These tenure groups provide a cross-sectional retention comparison. They are not true acquisition-month cohorts because the dataset does not contain customer acquisition dates or monthly activity histories.

## Visualizations

The project includes visualizations such as:

- Customer churn distribution
- Customer tenure analysis
- Contract-wise churn analysis
- Payment method analysis
- Monthly charges analysis
- Internet service analysis
- Support service analysis
- Cohort retention heatmap
- Customer risk segment analysis

Interactive Plotly visualizations are exported as HTML files.

## Power BI Dashboard

The Power BI dashboard is designed with three main pages:

### Page 1 – Executive Overview
- Total Customers
- Churned Customers
- Retained Customers
- Churn Rate
- Retention Rate
- Customer churn distribution
- Overall business KPIs

### Page 2 – Retention & Cohort Analysis
- Tenure-based retention analysis
- Cohort retention matrix
- Contract-wise churn comparison
- Payment method analysis
- Interactive filters and slicers

### Page 3 – Customer Risk Analysis
- High-risk customer segments
- Internet service analysis
- Technical support analysis
- Monthly charges analysis
- Customer risk comparisons

## Strategic Recommendations

Based on the analysis, the following strategies are recommended:

1. **Improve new customer onboarding:** Provide better onboarding support and engagement during the first 12 months.

2. **Encourage long-term contracts:** Introduce attractive benefits and discounts for customers choosing one-year and two-year contracts.

3. **Promote automatic payments:** Encourage customers to use automatic bank transfers or credit card payments.

4. **Improve technical support:** Offer better technical support to Fiber Optic customers.

5. **Develop targeted retention campaigns:** Identify high-risk customer segments and provide personalized offers.

6. **Monitor customer satisfaction:** Regularly collect customer feedback and resolve service-related issues.

## Project Structure

```text
Task_3_Telecom_Customer_Churn_Analysis/
│
├── Dataset/
│   ├── telco_customer_churn.csv
│   └── cleaned_telco_churn.csv
│
├── Python/
│   └── Telecom_Churn_Analysis.ipynb
│
├── Visulaization/
│   ├── churn_distribution.html
│   ├── tenure_analysis.html
│   ├── contract_analysis.html
│   ├── payment_analysis.html
│   └── cohort_retention_heatmap.html
│
├── PowerBI/
│   └── Telecom_Churn_Dashboard.pbix
│
├── Reports/
│   └── Telecom_Churn_Analysis_Report.pdf
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the `Task_3_Telecom_Customer_Churn_Analysis` folder.
3. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Telecom_Churn_Analysis.ipynb`.
6. Execute the notebook cells in sequence.
7. Open the exported HTML visualizations in a web browser.
8. Open the Power BI dashboard using Microsoft Power BI Desktop.

## Project Deliverables

- Cleaned dataset (`.csv`)
- Python analysis notebook (`.ipynb`)
- Interactive visualizations (`.html`)
- Power BI dashboard (`.pbix`)
- Churn analysis report (`.pdf`)
- Project documentation (`README.md`)

## Conclusion

This project demonstrates how data analytics and business intelligence tools can be used to understand customer behavior, identify churn patterns, and develop effective customer retention strategies.

The analysis provides actionable insights that can help telecommunications companies improve customer satisfaction, strengthen retention, and reduce customer attrition.

## Author

**Datheon Data Analytics & Power BI Internship**
