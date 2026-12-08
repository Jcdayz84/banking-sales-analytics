# Power BI Report – Banking Sales Analytics

## Project Overview

This Power BI report extends the Banking Sales Analytics
SQL Server project by providing interactive dashboards
for banking transaction analysis, customer segmentation,
account activity, and transaction rejection monitoring.

The project demonstrates an end-to-end data analytics
workflow, from relational database development and SQL
analysis to data modeling, DAX calculations, visualization,
and business reporting.

## Technologies Used

- Microsoft SQL Server 2025
- SQL Server Management Studio (SSMS)
- Power BI Desktop
- Power Query
- Data Analysis Expressions (DAX)
- Relational Data Modeling
- Transact-SQL (T-SQL)

## Dataset

The report uses a synthetic retail banking dataset.

| Entity | Records |
|---|---:|
| Branches | 5 |
| Customers | 1,000 |
| Banking products | 3 |
| Accounts | 1,649 |
| Transaction records | 29,668 |

Transaction date range:
January 1, 2025 – November 17, 2026.

## Data Model

The report uses a snowflake schema with one-to-many
relationships and single-direction filter propagation.

The main tables are:

- Sucursales (Branches)
- Clientes (Customers)
- Productos (Products)
- Cuentas (Accounts)
- Transacciones (Transactions)
- Calendario (Calendar)

The calendar table supports date filtering, period
comparisons, and time intelligence calculations.

## DAX and Analytical Techniques

The report implements:

- Reusable DAX measures
- Filter context management
- Conditional aggregation
- Safe division
- Distinct counts
- Percentage calculations
- Year-over-year comparisons (YoY)
- Year-to-date calculations (YTD)
- Month-to-date calculations (MTD)
- Blank and zero value handling
- Conditional formatting
- Visual interaction management
- Complete-month filtering

Key DAX functions include:

- CALCULATE
- COUNTROWS
- DISTINCTCOUNT
- SUM
- AVERAGE
- DIVIDE
- REMOVEFILTERS
- SAMEPERIODLASTYEAR
- TOTALYTD
- TOTALMTD
- COALESCE
- MAX
- EOMONTH

## Report Pages

### 1. Executive Summary

Provides an overview of banking transaction activity,
transaction amounts, customers, active accounts,
and approval and rejection rates.

Includes transaction distribution by customer segment,
transaction status, and transaction type.

### 2. Temporal Analysis

Provides monthly transaction and amount comparisons
between the selected year and the previous year.

Includes growth indicators and cumulative transaction
trends.

### 3. Temporal Detail

Provides detailed monthly and daily analytical tables,
including year-over-year variations, YTD calculations,
and MTD calculations.

Conditional formatting highlights positive and negative
variations.

### 4. Customers and Accounts

Analyzes customer segmentation, account status,
customer activity, banking products, and branch
distribution.

Includes branches without assigned customers.

### 5. Rejection Analysis

Analyzes transaction rejection rates, rejected amounts,
average transaction amounts, rejection reasons,
and monthly rejection trends.

Includes comparisons by customer segment and
transaction type.

## Key Performance Indicators

| Indicator | Result |
|---|---:|
| Total transaction records | 29,668 |
| Total recorded transaction amount | $229,328,735 |
| Approved transactions | 28,094 |
| Rejected transactions | 1,574 |
| Approval rate | 94.69% |
| Rejection rate | 5.31% |
| Rejected amount | $15,843,600 |
| Rejected amount percentage | 6.91% |
| Average approved amount | $7,598.96 |
| Average rejected amount | $10,065.82 |
| Total customers | 1,000 |
| Total accounts | 1,649 |
| Active accounts | 1,485 |
| Inactive accounts | 164 |
| Customers with transactions | 951 |
| Customers without transactions | 49 |
| Customer activity rate | 95.10% |

## Key Findings

- The Regular customer segment has the highest
  rejection rate at 5.67%.

- Outgoing transfers have the highest rejection rate
  by transaction type at 11.12%, followed by
  withdrawals at 10.34%.

- Rejected transactions have an average amount
  approximately 32.46% higher than approved
  transactions.

- Insufficient funds account for all recorded
  transaction rejections in the synthetic dataset.

- Approximately 90.05% of accounts are active.

- Sucursal Norte has no assigned customers.

- Between January and October, transaction volume
  increased by 0.72% in 2026 compared with 2025,
  while total recorded amounts increased by 0.53%.

## Data Validation

Report results were compared against SQL Server
queries to validate:

- Transaction counts and amounts
- Approval and rejection rates
- Customer and account counts
- Customer segmentation
- Monthly and yearly comparisons
- Branch distribution
- Rejection reasons

Additional checks addressed filter propagation,
visual interactions, DAX calculation context,
and incomplete reporting periods.

## Business Rules and Limitations

- All data is synthetic and does not represent
  real banking customers or financial institutions.

- Approved transfers are represented by outgoing
  and incoming transaction records. Transaction
  record counts should not be interpreted as
  unique banking operations.

- Total recorded amounts are not equivalent to
  revenue, profit, or net cash flow.

- Rejected amounts do not represent financial losses.

- November 2026 contains incomplete transaction data.

- Year-over-year comparisons for 2026 use complete,
  equivalent monthly periods.

- Account balances and account status represent
  snapshot information rather than historical
  daily balances.

- Year-over-year growth is unavailable for 2025
  because the dataset contains no 2024 records.

## Skills Demonstrated

- Data Analytics
- Business Intelligence
- SQL Server and T-SQL
- Power BI Dashboard Development
- DAX Development
- Data Modeling
- Data Quality and Validation
- Time Intelligence
- KPI Design
- Business Reporting
- Banking Transaction Analysis

## Project Disclaimer

This is an independent personal portfolio project
developed for learning and professional development.
It does not contain confidential, employer-owned,
or real customer information.
