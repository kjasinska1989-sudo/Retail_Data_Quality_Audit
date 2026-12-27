
# Retail Data Quality Audit & Business Impact Analysis

## Executive Summary

A data quality audit was conducted on 25 retail order records. Two duplicate records were removed, resulting in 23 unique orders.

The dataset achieved a completeness rate of 98.07% and a uniqueness rate of 100%. However, the overall validation rate was only 65.22%, falling 29.78 percentage points below the business target of 95%.

Eight records require further verification due to missing or invalid values.

Revenue readiness analysis identified that 14 out of 19 delivered orders met the defined revenue calculation requirements, resulting in a readiness rate of 73.68%.

The dataset is not yet suitable for complete and reliable financial reporting. Management should prioritise outstanding data quality issues and verify incorrect or missing values against original sales records.

## Project Overview

This project demonstrates a structured approach to data quality auditing, data cleaning, automated validation and business risk assessment using Google Sheets.

The objective was to identify data quality issues, measure their impact and assess whether the dataset was suitable for sales revenue reporting.

## Business Objectives

- Identify and remove duplicate records.
- Detect missing and inconsistent values.
- Standardise text fields.
- Implement automated data validation rules.
- Measure data quality against business targets.
- Document issues and assess business risks.
- Evaluate revenue readiness.
- Provide actionable recommendations.

## Dataset

The project uses a simulated retail dataset containing 25 order records and nine original data fields, with intentionally introduced data quality issues.

## Tools and Technical Skills

- Google Sheets
- COUNTIF and COUNTIFS
- COUNTUNIQUE and COUNTBLANK
- COUNTA and COUNT
- IF, AND and ISNUMBER
- TRIM, PROPER and UPPER
- SUMPRODUCT and LEN
- Nested functions
- Conditional formatting
- Data cleaning and validation
- KPI reporting
- Business risk assessment

## Data Cleaning Process

1. Preserved the original dataset.
2. Identified and removed duplicate records.
3. Analysed missing values.
4. Standardised customer names, cities, categories and order statuses.
5. Corrected identifiable spelling errors.
6. Applied automated data validation rules.
7. Flagged unresolved records for verification.
8. Created a data quality issue log.

## Data Quality KPIs

| Metric | Result |
|---|---:|
| Original Records | 25 |
| Duplicate Records Removed | 2 |
| Remaining Records | 23 |
| Missing Values | 4 |
| Completeness Rate | 98.07% |
| Uniqueness Rate | 100% |
| Valid Records | 15 |
| Records Requiring Verification | 8 |
| Validation Rate | 65.22% |
| Invalid Record Rate | 34.78% |

## Data Quality Targets

| Metric | Target | Actual | Status |
|---|---:|---:|---|
| Completeness Rate | 100% | 98.07% | FAIL |
| Uniqueness Rate | 100% | 100% | PASS |
| Validation Rate | 95% | 65.22% | FAIL |

## Data Quality Issues

| Issue | Potential Business Impact |
|---|---|
| Duplicate records | Overstated sales figures |
| Negative quantities | Understated revenue |
| Zero unit prices | Inaccurate revenue calculations |
| Discounts exceeding 100% | Negative calculated revenue |
| Invalid order dates | Inaccurate monthly reporting |
| Missing customer names | Incomplete customer analysis |
| Missing cities | Incomplete regional analysis |
| Missing quantities | Unreliable revenue calculations |
| Missing discounts | Potentially inaccurate revenue |

## Revenue Readiness Analysis

| Metric | Result |
|---|---:|
| Total Delivered Orders | 19 |
| Revenue Ready Orders | 14 |
| Delivered Orders Requiring Verification | 5 |
| Revenue Readiness Rate | 73.68% |

Revenue readiness was assessed independently of overall data quality. Orders with missing customer names, cities or invalid dates may still meet revenue calculation requirements but may not be suitable for customer, regional or monthly reporting.

## Business Recommendations

- Prioritise issues affecting financial calculations.
- Verify missing and invalid values against original sales records.
- Introduce automated validation at the point of data entry.
- Monitor data quality KPIs regularly.
- Maintain a central data quality issue log.
- Review unresolved issues before publishing financial reports.
- Avoid replacing missing values based on assumptions.

## Project Structure

- Raw_Data – Original dataset
- Clean_Data – Cleaned and validated records
- Quality_Report – Data quality KPIs and revenue readiness
- Issue_Log – Documented issues, severity, business impact and recommended actions


## Data Quality Dashboard

### Data Quality Targets vs Actual

![Data Quality Targets](Data%20Quality%20Targets.png)

### Record Validation

![Record Validation](Record%20Validation.png)

### Revenue Readiness

![Revenue Readiness](Revenue%20Readiness.png)

## Project File

[Download Retail Data Quality Audit](Retail_Data_Quality_Audit.xlsx)


## Author

Kamila Jasinska

Aspiring Data Quality Analyst | Data Analyst

Google Sheets | Excel | SQL | Power BI

