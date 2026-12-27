# ATM Cash Management at BIAT

## Project Overview

This project focuses on designing a Business Intelligence prototype to support ATM cash management through data integration, analytics, monthly cash-balance forecasting and alert monitoring.

## Objectives

- Design a Data Warehouse using a fact constellation schema.
- Develop ETL workflows for data cleaning and integration.
- Analyze ATM withdrawal transactions and cash balances.
- Compare monthly cash-balance forecasting models.
- Build interactive Power BI dashboards and a cash monitoring alert prototype.

## Tools & Technologies

- **Database:** PostgreSQL
- **ETL:** Talaxie Open Studio for Data Integration
- **Data Visualization:** Power BI, DAX
- **Analytics:** Python, forecasting models
- **Data Modeling:** Data Warehouse, Fact Constellation Schema
## Project Screenshots

### Data Warehouse Architecture
![Data Warehouse](images/data-warehouse-schema.png)

### ETL Workflow
![ETL Workflow](images/etl-workflow.png)

### Power BI Dashboard
![Power BI Dashboard](images/power-bi-overview.png)

## Key Achievements

- Designed a Data Warehouse with 3 fact tables and 5 dimensions.
- Developed 3 chained ETL jobs.
- Processed 144,036 account snapshots, reduced to 12,003 distinct accounts during data preparation.
- Analyzed 730,547 ATM withdrawals from 2025.
- Compared forecasting models and designed a prototype for cash monitoring and alerts.

## Project Structure

```text
atm-cash-management-biat/
│
├── README.md
├── documentation/
├── sql/
├── etl/
├── power-bi/
└── images/
```

## Important Note

This repository presents an academic project developed during my end-of-studies internship. Any shared examples or screenshots will use anonymized or synthetic data. No confidential company or customer information is included.
