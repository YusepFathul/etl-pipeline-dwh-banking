
# ETL Data Warehouse Development — ID/X Partners

Author: Yusep Fathul Anwar  
Program: Rakamin Academy × ID/X Partners — Data Engineer Project Based Internship  
Role: Data Engineer  
Tools & Technologies: Pentaho Data Integration (PDI), SQL Server, SSMS, Excel, CSV  
Project Type: ETL Pipeline & Data Warehouse Development

---

## Project Overview

This project focuses on building a centralized Data Warehouse (DWH) for a banking industry case study provided by ID/X Partners.  
The main objective is to integrate transaction and customer-related data from multiple heterogeneous data sources into a single analytical repository to improve reporting efficiency and operational analysis.

The ETL pipeline extracts data from Excel files, CSV files, and SQL Server databases, then transforms and loads the data into a structured Data Warehouse consisting of dimension and fact tables.

The project also implements analytical Stored Procedures to support transaction monitoring and customer balance analysis.

---

# Data Sources

The Data Warehouse integrates data from multiple sources:

| Source | Type |
|---|---|
| transaction_excel | Excel File (.xlsx) |
| transaction_csv | CSV File (.csv) |
| transaction_db | SQL Server Database |
| account | SQL Server Database |
| customer | SQL Server Database |
| branch | SQL Server Database |
| city | SQL Server Database |
| state | SQL Server Database |

---

# Objectives

- Build a centralized Data Warehouse (DWH)
- Integrate multi-source transaction data
- Automate ETL processes using Pentaho
- Eliminate duplicate transaction records
- Improve reporting and analytical efficiency
- Implement analytical Stored Procedures for business insights

---

# Data Warehouse Architecture

The architecture follows a standard ETL workflow:

```text
Source Systems (Excel, CSV, SQL Server)
            ↓
ETL Process (Pentaho Data Integration)
            ↓
Data Warehouse (SQL Server)
            ↓
Reporting & Analytics
```

---

# Database Design

The Data Warehouse consists of:

## Dimension Tables

### DimCustomer

Contains customer information.

| Column |
|---|
| CustomerID |
| CustomerName |
| Address |
| CityName |
| StateName |
| Age |
| Gender |
| Email |

### Transformation Rules

- All text columns converted to uppercase
- Exception:
  - CustomerID
  - Age
  - Email

---

### DimAccount

| Column |
|---|
| AccountID |
| CustomerID |
| AccountType |
| Balance |
| DateOpened |
| Status |

---

### DimBranch

| Column |
|---|
| BranchID |
| BranchName |
| CityName |
| StateName |

---

## Fact Table

### FactTransaction

| Column |
|---|
| TransactionID |
| AccountID |
| BranchID |
| TransactionDate |
| Amount |
| TransactionType |

---

# ETL Pipeline

## 1. Dimension ETL Process

Separate ETL pipelines were created for:

- DimCustomer
- DimAccount
- DimBranch

### Main Activities

- Extract data from SQL Server source database
- Data cleansing and formatting
- Column standardization using PascalCase naming convention
- Data transformation to uppercase format
- Load into dimension tables

---

## 2. Fact ETL Process

The FactTransaction pipeline combines transaction data from:

- Excel
- CSV
- SQL Server

### ETL Workflow

#### Extract

Retrieve transaction data from:
- transaction_excel.xlsx
- transaction_csv.csv
- transaction_db

#### Transform

- Standardize date formats
- Align column structures
- Normalize metadata values
- Clean inconsistent records

#### Deduplication

Duplicate transactions are removed using unique transaction validation logic before loading into the warehouse.

#### Load

Load cleaned and integrated data into FactTransaction table.

---

# Stored Procedures

## 1. DailyTransaction

This Stored Procedure summarizes daily transaction activity.

### Parameters

- `@start_date`
- `@end_date`

### Output

| Column |
|---|
| Date |
| TotalTransactions |
| TotalAmount |

### Functionality

- Counts total transactions per day
- Calculates total transaction amount
- Filters data based on date range

---

## 2. BalancePerCustomer

This Stored Procedure calculates current customer balances.

### Parameter

- `@name`

### Output

| Column |
|---|
| CustomerName |
| AccountType |
| Balance |
| CurrentBalance |

### Business Logic

- Deposit transactions increase balance
- Non-deposit transactions reduce balance
- Only active accounts are included

---

# Workflow Summary

| Stage | Process Description |
|---|---|
| Data Extraction | Retrieve data from Excel, CSV, and SQL Server |
| Data Transformation | Clean, standardize, and normalize data |
| Data Integration | Merge multiple transaction sources |
| Deduplication | Remove duplicate transaction records |
| Data Loading | Insert transformed data into DWH |
| Validation | Verify ETL results using SQL queries |
| Analytics | Execute Stored Procedures for reporting |

---

# Key Results

- Successfully built a centralized Data Warehouse
- Automated ETL process from multiple heterogeneous sources
- Eliminated duplicate transaction records
- Improved reporting readiness and analytical accessibility
- Implemented reusable analytical Stored Procedures
- Enabled faster transaction and balance analysis

---

# Technologies Used

| Technology | Function |
|---|---|
| Pentaho Data Integration (PDI) | ETL Pipeline Development |
| SQL Server | Data Warehouse Database |
| SQL Server Management Studio (SSMS) | Database Management & Querying |
| Excel | Transaction Source File |
| CSV | Transaction Source File |

---

# Conclusion

This project successfully demonstrates the implementation of a complete ETL pipeline and Data Warehouse architecture using Pentaho and SQL Server.

The system integrates data from multiple sources, performs transformation and deduplication processes, and provides analytical capabilities through Stored Procedures.

The project reflects practical Data Engineering concepts including:
- ETL orchestration
- Data integration
- Data cleansing
- Data Warehouse modeling
- SQL-based analytical processing
- Multi-source transaction consolidation
