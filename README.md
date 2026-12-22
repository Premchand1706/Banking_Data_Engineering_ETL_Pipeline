# Banking Data Engineering ETL Pipeline

## Overview

The Banking Data Engineering ETL Pipeline is a Python-based project designed to clean, transform, validate, and manage banking datasets. It focuses on improving data quality, maintaining consistency, identifying duplicate records, and preparing reliable datasets for further analysis and database integration.

The pipeline uses Python and Pandas to perform data exploration, preprocessing, validation, and automated data quality reporting.

## Project Objectives

- Develop a structured ETL pipeline for banking datasets.
- Clean and standardize raw banking data.
- Identify duplicate and invalid records.
- Handle missing values and inconsistent data.
- Validate relationships between customers, accounts, branches, and transactions.
- Maintain data integrity through validation rules.
- Separate rejected and unresolved records for investigation.
- Prepare validated datasets for downstream integration and analytics.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | ETL pipeline development |
| Pandas | Data cleaning and transformation |
| CSV | Data storage and exchange |
| MySQL | Target database integration |
| Power BI | Business intelligence and visualization |
| VS Code | Development environment |
| Git & GitHub | Version control |

## Project Architecture

The project follows a structured ETL workflow:

1. **Extract:** Read raw banking datasets from CSV files.
2. **Transform:** Clean, standardize, and process datasets using Python and Pandas.
3. **Validate:** Identify duplicates, missing values, invalid records, and reference inconsistencies.
4. **Prepare:** Generate final validated datasets for downstream database integration.
5. **Report:** Generate data quality summaries and validation reports.

## Datasets

The project processes four primary banking datasets:

- **Customers:** Customer information and contact details.
- **Accounts:** Account information, account types, balances, and customer references.
- **Branches:** Banking branch information.
- **Transactions:** Transaction IDs, account references, amounts, dates, modes, and statuses.

## Data Engineering Workflow

### 1. Data Exploration

- Inspected raw banking datasets.
- Examined dataset structures, columns, and data types.
- Identified missing values and potential inconsistencies.
- Analysed the quality of incoming records.

### 2. Data Cleaning

- Standardized identifiers and data formats.
- Handled missing and invalid values.
- Detected and removed exact duplicate records.
- Validated dates, transaction types, statuses, and modes.
- Generated separate cleaned and rejected datasets.

### 3. Data Validation

- Checked uniqueness of customer, account, and branch identifiers.
- Validated customer-account relationships.
- Validated account-branch relationships.
- Checked transaction-account references.
- Identified duplicate transaction IDs with conflicting amounts.
- Verified transaction amounts and other transaction fields.

### 4. Rejected and Quarantined Records

- Separated invalid master records.
- Quarantined duplicate transactions with conflicting amounts.
- Isolated transactions referencing invalid accounts.
- Preserved unresolved records for further investigation.

### 5. Final Data Preparation

- Generated clean banking datasets.
- Prepared final transaction records.
- Created data quality and validation reports.
- Performed automated verification checks.
- Organized the final data handover package.

## Data Processing Results

| Dataset / Metric | Result |
| --- | ---: |
| Original transaction records | 1,503 |
| Cleaned transaction records | 1,261 |
| Final prepared transactions | 1,258 |
| Quarantined transactions | 3 |
| Clean customer records | 320 |
| Clean account records | 418 |
| Clean branch records | 12 |
| Automated verification checks passed | 6 |

## Data Quality Highlights

- Identified duplicate transaction IDs with conflicting transaction amounts.
- Detected transactions linked to invalid account references.
- Identified missing optional customer contact details.
- Validated relationships across banking datasets.
- Preserved unresolved records for investigation.
- Successfully passed six automated final dataset verification checks.

## Key Features

- Python-based ETL pipeline.
- Automated data cleaning and transformation.
- Duplicate detection.
- Missing-value identification.
- Data standardization.
- Referential integrity validation.
- Invalid record segregation.
- Transaction quarantine management.
- Automated data quality reporting.
- Final dataset verification.

## Future Enhancements

- Implement automated MySQL data loading.
- Develop advanced transaction anomaly detection.
- Integrate PySpark for large-scale data processing.
- Schedule automated ETL execution.
- Develop interactive Power BI dashboards.
- Implement cloud-based data pipeline deployment.

## Conclusion

The Banking Data Engineering ETL Pipeline demonstrates a structured approach to banking data processing through data extraction, cleaning, transformation, validation, and quality reporting. It provides reliable and verified datasets that can support downstream database integration, business intelligence, and banking analytics.

---

**Technologies:** Python | Pandas | MySQL | Power BI | ETL | Data Engineering
