# Telecom Customer Churn Analysis-Excel

## Project Overview

This project analyses customer churn in a telecommunications business using **Microsoft Excel**. The objective is to understand customer status and explore churn patterns across contract types, internet services, and payment methods.

The project covers data cleaning, data validation, exploratory analysis using Pivot Tables and Pivot Charts, KPI creation, and an interactive Excel dashboard.

## Project Details

| Item | Description |
|---|---|
| Project | Telecom Customer Churn Analysis |
| Tool | Microsoft Excel |
| Dataset source | Maven Analytics |
| Original records in workbook | 7,043 |
| Records after cleaning | 6,923 |
| Columns | 18 |

## Business Objectives

- Understand the distribution of joined, stayed, and churned customers.
- Examine churn across different contract types.
- Explore churn by internet service type.
- Identify the payment methods used by churned customers.
- Present key metrics and patterns in an interactive dashboard.

## Data Cleaning and Preparation

The workbook contains a raw data sheet and a cleaned data sheet. The cleaning process documented in this project includes:

1. **Missing values:** Used Excel's `COUNTBLANK()` function to identify blanks. Replaced blanks in Offer with `No Offer`, and blanks in Internet Type, Churn Category, and Churn Reason with `Not Applicable`.
2. **Duplicate check:** Checked the data for duplicate records.
3. **Data types:** Converted relevant fields to appropriate data types, including numeric fields.
4. **Standardisation:** Used `PROPER()` to standardise text capitalisation and `TRIM()` to remove unnecessary spaces.
5. **Invalid values:** Identified and removed 120 records with negative monthly charges.
6. **Outlier review:** Reviewed unusually high or low numerical values and retained valid records rather than removing them without verification.

After cleaning, the workbook contains **6,923 customer records and 18 columns**.

## Analysis and Dashboard

Pivot Tables and Pivot Charts were created to examine four areas:

- **Customer status distribution:** Compared Joined, Stayed, and Churned customers.
- **Churn by contract:** Compared churn across Month-to-Month, One Year, and Two Year contracts.
- **Churn by internet type:** Examined churn across Cable, DSL, Fiber Optic, and Not Applicable categories.
- **Churn by payment method:** Compared Bank Withdrawal, Credit Card, and Mailed Check.

### Dashboard KPIs

The dashboard displays four key metrics:

| KPI | Result |
|---|---:|
| Total customers | 6,923 |
| Churned customers | 1,839 |
| Retained (Stayed) customers | 4,636 |
| Churn rate | 26.56% |

**Churn rate formula:**

```excel
= Churned Customers / Total Customers * 100
```

### Interactive Filters

The dashboard includes slicers for:

- Contract
- Payment Method
- Internet Type

These slicers are connected to the Pivot Tables and Pivot Charts, allowing users to filter the dashboard and explore customer churn patterns interactively.

## Key Observations

Based on the Pivot Table results documented in the project:

- 1,839 customers are marked as Churned, 4,636 as Stayed, and 448 as Joined.
- Month-to-Month contracts account for 1,625 of the churned customers shown in the contract analysis.
- Fiber Optic accounts for 1,219 churned customers in the internet-type analysis.
- Bank Withdrawal accounts for 1,311 churned customers in the payment-method analysis.

These are counts from the workbook's analysis, not proof that a particular factor causes churn.

## Excel Skills Demonstrated

- Data cleaning and validation
- `COUNTBLANK()`
- `PROPER()` and `TRIM()`
- Data type conversion
- Duplicate checking
- Pivot Tables and Pivot Charts
- KPI calculations
- Interactive slicers
- Dashboard design and data visualisation

## Repository Contents

Suggested repository structure:

```text
Telecom-Customer-Churn-Analysis/
│
├── README.md
├── Telecom_Customer_Churn_Analysis.xlsx
└── Project_Documentation.pdf
```

- `Telecom_Customer_Churn_Analysis.xlsx` — Excel workbook containing raw data, cleaned data, Pivot Table analysis, and the interactive dashboard.
- `Project_Documentation.pdf` — Project report describing the objective, cleaning process, analysis, and dashboard.

## How to Explore the Project

1. Download or clone this repository.
2. Open `Telecom_Customer_Churn_Analysis.xlsx` in Microsoft Excel.
3. Review the `raw data` and `Cleaned_data` worksheets.
4. Explore the `p_table` worksheet for Pivot Table analysis.
5. Open the `Dashboard` worksheet.
6. Use the Contract, Payment Method, and Internet Type slicers to interact with the dashboard.

## Conclusion

This project uses Microsoft Excel to prepare and analyse telecom customer data and present churn-related patterns through Pivot Tables, Pivot Charts, KPI cards, and an interactive dashboard. It demonstrates practical skills in data preparation, analysis, and visualisation.

## Acknowledgement

Dataset source: **Maven Analytics**.
