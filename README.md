# Indian Banking Sector – Digital Payment & Financial Performance Analysis

<p align="center">
  <strong>Banking Analytics & Digital Payment Intelligence</strong><br>
  A data analytics project using MySQL and Microsoft Power BI
</p>

---

## Project Overview

**Indian Banking Sector – Digital Payment & Financial Performance Analysis** explores banking performance, digital payment infrastructure, and card transaction patterns across Indian banks.

The project uses monthly banking and payment-system datasets published by the **Reserve Bank of India (RBI)**, covering **January to October 2026**. The monthly datasets are consolidated and analysed to identify transaction trends, compare banks and bank groups, and understand the distribution of digital payment infrastructure.

MySQL is used for database development, data storage, and SQL-based analysis. Power Query supports data preparation and consolidation, while Microsoft Power BI is used to develop interactive dashboards and communicate business insights.

## Project Details

| Item | Details |
|---|---|
| **Project Name** | Indian Banking Sector – Digital Payment & Financial Performance Analysis |
| **Industry** | Banking & Financial Services |
| **Data Source** | Reserve Bank of India (RBI) |
| **Dataset Period** | January–October 2026 |
| **Primary Technology** | MySQL |
| **Database Tool** | MySQL Workbench |
| **Data Transformation** | Power Query |
| **Dashboard & Visualization** | Microsoft Power BI Desktop |
| **Calculation Language** | DAX |

## Author & Training Details

| Field | Details |
|---|---|
| **Student Code** | AF05360787 |
| **Student Name** | Jeya Sree C |
| **Training Organization** | Anudip Foundation |
| **Course** | ANP-D8286 Data and Business Analyst with AI |
| **Project Name** | Indian Banking Sector – Digital Payment & Financial Performance Analysis |

## Business Problem

The Indian banking sector generates large amounts of monthly data about transactions, payment infrastructure, and card usage. Analysing multiple monthly datasets separately can make it difficult to identify overall trends, compare banking institutions, and evaluate changes in digital payment infrastructure.

This project consolidates RBI banking datasets and uses SQL and Power BI to explore questions such as:

- Which banks record higher transaction volumes and values?
- How do transaction volumes and values change month by month?
- How is ATM, PoS, micro ATM, and UPI QR infrastructure distributed?
- How do credit card and debit card transactions compare?
- Which transaction channels contribute to card transaction activity?
- How do digital payment indicators differ across bank groups?

## Project Objectives

- Develop and manage a structured banking database using MySQL.
- Import, clean, validate, and combine monthly RBI datasets.
- Perform SQL-based business analysis.
- Analyse transaction volume and transaction value.
- Compare digital payment infrastructure across banks and bank groups.
- Examine ATM, PoS, micro ATM, Bharat QR, and UPI QR infrastructure.
- Analyse credit card and debit card distribution and transactions.
- Create analytical measures using DAX.
- Develop interactive Power BI dashboards.
- Present findings through data visualizations and evidence-based recommendations.

## Dataset Information

- **Source:** [Reserve Bank of India (RBI)](https://www.rbi.org.in/)
- **Coverage:** January 2026 to October 2026
- **Format:** Monthly Excel / CSV datasets, depending on the downloaded source files
- **Data type:** Banking transaction and digital payment infrastructure data

### Main Data Areas

| Data Area | Example Fields |
|---|---|
| Bank Information | Serial number, bank group, month, bank name |
| Digital Payment Infrastructure | On-site ATM, off-site ATM, PoS terminals, micro ATMs, Bharat QR codes, UPI QR codes |
| Card Infrastructure | Credit cards, debit cards |
| Credit Card Transactions | PoS, online, other, and ATM withdrawal transaction volumes and values |
| Debit Card Transactions | PoS, online, other, ATM withdrawal, and PoS withdrawal transaction volumes and values |

**Data note:** Transaction-value fields are recorded in **Rs' thousand** where specified by the RBI source. Refer to the source dataset for the unit and definition of each field.

## Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| **MySQL** | Database development, data storage, and SQL analysis |
| **MySQL Workbench** | Database and query management |
| **SQL** | Data retrieval, aggregation, comparison, and business analysis |
| **Power Query** | Data cleaning, transformation, and appending monthly tables |
| **Microsoft Power BI Desktop** | Data modelling, report development, and visualization |
| **DAX** | KPI measures and analytical calculations |

## Project Workflow

1. **Data Collection** – Obtain the monthly banking datasets from the RBI source.
2. **Data Understanding and Cleaning** – Inspect columns, data types, missing values, duplicate records, and bank information.
3. **MySQL Database Development** – Create the project database, import monthly datasets, validate records, and run SQL queries.
4. **Power Query Transformation** – Connect Power BI to MySQL, clean and standardize data, and append monthly tables into a consolidated dataset.
5. **SQL Business Analysis** – Use filtering, grouping, aggregation, joins, subqueries, CTEs, and other SQL features to investigate business questions.
6. **Power BI Development** – Create the data model, develop DAX measures, and build interactive report pages.
7. **Insights and Recommendations** – Interpret the results and prepare recommendations supported by the analysis.

## Database Design

- **Database:** `indian_banking_analysis`
- **Consolidated table:** `Bank_Combined`

The consolidated table stores bank information, monthly reporting details, digital infrastructure indicators, and credit/debit card transaction information.

> **Database design note:** Serial numbers should not be treated as a reliable business identifier unless uniqueness has been validated.

## Power BI Dashboards

The report is organized into three interactive dashboard pages.

### 1. Banking Performance Analysis

**Purpose:** Analyse the overall transaction and financial performance of Indian banks.

**KPI cards**
- Total Banks
- Total Transaction Volume
- Total Transaction Value
- Average Transaction Value

**Visualizations**
- Monthly Transaction Volume Trend – Line Chart
- Bank-wise Transaction Volume – Bar Chart
- Bank Group-wise Transaction Value – Column Chart
- Monthly Transaction Value Analysis – Area / Line Chart

**Slicers**
- Month
- Bank Group

**Example business questions**
- Which month recorded the highest transaction volume?
- Which bank contributes the highest transaction value?

### 2. Digital Payment & Infrastructure Analysis

**Purpose:** Evaluate digital payment infrastructure across Indian banks.

**KPI cards**
- Total ATM
- Total PoS Terminals
- Total Micro ATMs
- Total UPI QR Codes

**Visualizations**
- ATM Infrastructure Split – Donut Chart
- Monthly UPI QR Infrastructure Trend – Line Chart
- Top 10 Banks by PoS Terminals – Bar Chart
- Bank Group-wise Digital Infrastructure – Stacked Column Chart

**Slicers**
- Month
- Bank Group

**Example business questions**
- Which bank has the highest ATM infrastructure?
- Which bank has the highest number of PoS terminals?
- Which bank group contributes the highest UPI QR infrastructure?

### 3. Card Transaction & Channel Analysis

**Purpose:** Analyse credit and debit card distribution, transaction activity, and payment-channel performance.

**KPI cards**
- Total Credit Cards
- Total Debit Cards
- Credit Card Transaction Volume
- Debit Card Transaction Volume
- Total Card Transaction Value

**Visualizations**
- Credit vs Debit Transaction Trend – Line Chart
- Bank-wise Card Transaction Value – Clustered Bar Chart
- Channel-wise Card Transaction Analysis – Stacked Column Chart

**Slicers**
- Month
- Bank Name

**Example business questions**
- Which bank has the highest number of credit cards?
- Which card type contributes the highest transaction volume?
- Which transaction channel contributes the highest card transaction volume?
- Which bank records the highest card transaction value?

## Key Performance Indicators

The project includes measures such as:

- Total Banks
- Total Transaction Volume
- Total Transaction Value
- Average Transaction Value
- Transaction Volume Growth %
- Transaction Value Growth %
- Bank Market Share %
- Total ATM
- Total On-site ATM
- Total Off-site ATM
- Total PoS Terminals
- Total Micro ATMs
- Total Bharat QR Codes
- Total UPI QR Codes
- UPI QR Growth %
- Total Credit Cards
- Total Debit Cards
- Credit Card Transaction Volume
- Debit Card Transaction Volume
- Credit Card Transaction Value
- Debit Card Transaction Value
- Total Card Transaction Volume
- Total Card Transaction Value

## SQL Analysis Areas

The MySQL analysis can use:

- `SELECT`, `WHERE`, and `ORDER BY`
- `GROUP BY` and `HAVING`
- Aggregate functions
- `CASE` statements
- `JOIN` operations
- Subqueries and Common Table Expressions (CTEs)
- Window functions
- Date and time functions
- Views and indexing

## Expected Business Insights

The analysis is designed to examine:

- Overall banking transaction performance.
- Monthly transaction volume and value trends.
- Banks and bank groups with higher transaction activity.
- ATM and PoS infrastructure distribution.
- UPI QR code distribution and changes over time.
- Differences in credit and debit card distribution.
- Credit and debit card transaction trends.
- Transaction-channel contributions.
- Banks with higher card transaction values.

Recommendations should be made only when supported by the actual dataset and analytical findings.

## Project Deliverables

- Original monthly RBI datasets
- Consolidated banking dataset
- MySQL database and table scripts
- Data cleaning and validation work
- SQL business analysis queries
- Power BI data model
- DAX measures and calculations
- Power BI report file (`.pbix`)
- Three interactive dashboard pages
- Business insights and recommendations
- Project documentation

## Project Limitations

- The analysis covers January to October 2026.
- Results depend on the availability and consistency of published RBI datasets.
- Some bank-level records or data fields may be missing or unavailable.
- Reporting definitions and data availability may vary by month.
- Transaction values use the units specified by the RBI source.
- Historical trends do not necessarily represent future banking performance.
- The project does not include individual customer-level information or real-time transaction monitoring.

## Repository Structure

A suggested structure for organizing the project files:

```text
indian-banking-digital-payment-analysis/
├── data/
│   ├── raw/
│   └── processed/
├── sql/
│   ├── database_setup.sql
│   └── business_analysis_queries.sql
├── powerbi/
│   └── indian_banking_analysis.pbix
├── screenshots/
│   ├── banking_performance.png
│   ├── digital_payment_infrastructure.png
│   └── card_transaction_analysis.png
├── documentation/
│   └── project_documentation.pdf
└── README.md
```

*This is a suggested layout. Add only the folders and files that are included in the repository.*

## Final Outcome

This project demonstrates how published banking and payment-system datasets can be transformed into meaningful business insights using MySQL, SQL, Power Query, DAX, and Microsoft Power BI.

It provides practical experience in database development, data cleaning, data transformation, business analysis, data modelling, KPI development, dashboard design, and business intelligence.

---

## Author

**Jeya Sree C**  
Student Code: **AF05360787**  
Training Organization: **Anudip Foundation**  
Course: **ANP-D8286 Data and Business Analyst with AI**

