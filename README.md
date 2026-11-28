# Banking Data Analytics | SQL & Power BI

An end-to-end banking analytics portfolio project combining SQL-based data preparation with interactive Power BI reporting.

## Project overview
The project explores customer demographics, deposits, loans, business lending, credit card balances and customer segmentation to support banking performance analysis.

## Tools and workflow

**Raw banking data → SQL cleaning and preparation → Power BI data model → DAX measures → Interactive reports**

- SQL: data cleaning and preparation (as described by the project author).
- Power BI Desktop: report development and interactive visualizations.
- DAX: measure-based KPI reporting.

## Business objectives
- Monitor customer counts and financial balances.
- Compare lending and deposits across branches and income bands.
- Evaluate financial metrics across loyalty classifications.
- Explore customer demographics and dataset-defined risk indicators.

## Report pages

| Page | Features |
| --- | --- |
| Home | Six KPI cards: total customers, estimated income, bank deposits, bank loans, business lending and credit card balance; gender and branch slicers; navigation buttons. |
| Analysis | Loans by branch (treemap), deposits by income band (line chart), loans by income band (donut), financial metrics by loyalty classification (clustered bar), four KPI cards and gender slicer. |
| Summary | Customer detail table, deposits and estimated income by nationality, business lending and estimated income by loyalty classification, gender and branch slicers. |

## Key performance indicators
- Total Customers
- Total Estimated Income
- Total Bank Deposits
- Total Bank Loans
- Total Business Lending
- Total Credit Card Balance
- Loan Deposit Ratio
- High Risk Customers

## Dataset fields
The report references a model table named `project bank`, including Client ID, Name, Joined Bank, Gender, Branch_ID, Nationality, Income_Band, Loyalty Classification, Saving Accounts, Bank Deposits, Bank Loans, Business Lending, Estimated Income and Credit Card Balance (via its named measure).

## SQL data preparation
SQL was used for cleaning the banking data according to the project author. The original SQL script, database dialect and raw dataset were not supplied with this report. Add the actual scripts to `sql/` before publishing to demonstrate the precise cleaning operations and make the workflow reproducible. Do not treat suggested checks (duplicates, missing values, data types and category consistency) as verified completed operations.

## Repository structure
```text
Banking-Data-Analytics-SQL-PowerBI/
├── Banking Project.pbix
└── README.md
```
Recommended additions: `sql/data_cleaning.sql` (original script) and `screenshots/` (Home, Analysis and Summary images).

## How to use
1. Download the PBIX file and open it in Microsoft Power BI Desktop.
2. Explore Home, Analysis and Summary.
3. Use the gender and branch slicers to explore available segments.
4. To reproduce the SQL preparation or refresh the report, obtain the original data, SQL scripts and source connection details.

## Analytical capabilities
The report supports branch-level lending comparisons, income-band analysis, loyalty segmentation and demographic comparisons. Numerical findings, DAX definitions, risk thresholds and interactive behavior have not been independently validated. The income-band line chart compares categories, not a time series.

## Privacy and limitations
The report contains customer-level fields including names, IDs and financial information. Verify that the embedded data is synthetic or appropriately anonymized and authorized for public sharing before uploading the PBIX. Keep the repository private until verified. Dataset provenance, currency, SQL dialect and risk methodology are not documented in the supplied materials. Risk indicators are for descriptive portfolio analysis, not validated credit decisions.

## Future enhancements
- Include original SQL scripts and data dictionary.
- Document and validate KPI formulas and risk definitions.
- Add anonymized screenshots and reproducible data preparation instructions.
- Validate dashboard totals against SQL aggregates.
