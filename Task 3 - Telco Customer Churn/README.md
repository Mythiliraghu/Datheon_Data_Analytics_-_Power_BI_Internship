# Telco Customer Churn Analysis

## Project Overview
This project explores customer churn in a telecommunications company using Python and exploratory data analysis (EDA). The objective is to identify customer groups with higher churn rates and understand factors associated with customer retention.

## Dataset
- Total records: 7,043 customers
- Total columns: 21
- Target variable: Churn

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning
- Converted TotalCharges into a numeric data type.
- Identified 11 missing values created during conversion.
- Replaced these missing values with 0 because the corresponding customers had zero tenure.
- Checked the dataset for duplicate records.

## Key Findings
1. Overall customer churn rate was 26.54%.
2. Month-to-month contract customers had a churn rate of 42.71%.
3. Customers with 0–12 months of tenure had a churn rate of 47.44%.
4. Fiber optic customers had a churn rate of 41.89%.
5. Electronic check users had a churn rate of 45.29%.
6. Customers without technical support had a churn rate of 41.64%.

## Business Recommendations
- Improve onboarding and engagement for new customers.
- Encourage longer-term contracts through suitable retention offers.
- Investigate customer concerns related to fiber optic services.
- Encourage convenient automatic payment methods.
- Improve technical support accessibility and customer assistance.

## Project Files
- `Telco_Customer_Churn_Analysis.ipynb` – Analysis notebook
- `telco_customer_churn_cleaned.csv` – Cleaned dataset
- `Four_charts` – EDA visualizations

## Conclusion
The analysis highlights customer tenure, contract type, internet service, payment method, and technical support as useful factors for understanding churn. These insights can help the business develop targeted customer retention strategies.
