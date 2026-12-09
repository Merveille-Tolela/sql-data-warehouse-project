
# SQL Data Warehouse Project

## Building a Modern Data Warehouse Using SQL Server

## 📌 Project Overview

This project demonstrates the design and implementation of a modern SQL Data Warehouse using Microsoft SQL Server.

The objective is to build a complete end-to-end data warehousing solution, starting from raw data ingestion and progressing through data cleaning, transformation, and business-ready data modeling.

The project follows the **Medallion Architecture**, consisting of three layers:

- **Bronze Layer:** Stores raw data from source systems.
- **Silver Layer:** Cleans, standardizes, and transforms the raw data.
- **Gold Layer:** Contains business-ready data structured for reporting and analytics.

The final solution integrates data from CRM and ERP source systems into a centralized data warehouse using SQL-based ETL processes.

---

## 🎯 Project Objectives

- Design and implement a modern SQL Data Warehouse.
- Integrate data from multiple source systems.
- Develop ETL processes using SQL Server.
- Apply data cleansing and transformation techniques.
- Implement Bronze, Silver, and Gold architecture layers.
- Develop stored procedures to automate data loading.
- Create a Star Schema data model for analytical reporting.
- Build fact and dimension tables to support business intelligence.

---

## 🏗️ Data Architecture

The project follows the Medallion Architecture:

### 1. Bronze Layer – Raw Data

The Bronze Layer stores data exactly as received from the source systems.

**Key activities:**
- Import raw CRM and ERP datasets.
- Create database tables using DDL scripts.
- Load source data into Bronze tables.
- Preserve the original structure of the source data.

### 2. Silver Layer – Cleaned and Transformed Data

The Silver Layer is responsible for cleaning, standardizing, and preparing data for analytical use.

**Key activities:**
- Remove duplicate records.
- Handle missing and invalid values.
- Standardize data formats.
- Resolve data quality issues.
- Apply business transformation rules.
- Load cleaned data into Silver tables.

### 3. Gold Layer – Business-Ready Data

The Gold Layer contains the final analytical data model.

It follows a Star Schema design consisting of fact and dimension tables.

**Key activities:**
- Create dimension tables.
- Create fact tables.
- Define relationships between tables.
- Develop a business-friendly data model.
- Prepare data for reporting and analytics.

---

## 🔄 ETL Process

The project implements an ETL (Extract, Transform, Load) process:

1. **Extract:** Retrieve raw data from CRM and ERP source systems.
2. **Transform:** Clean, validate, standardize, and transform the data.
3. **Load:** Load the processed data into the appropriate data warehouse layers.

Stored procedures are developed to automate and manage the data loading process.

---

## 🗂️ Data Sources

The project uses two main source systems:

### CRM (Customer Relationship Management)

| Source Table | Description |
|---|---|
| `crm_cust_info` | Customer information |
| `crm_prd_info` | Product information |
| `crm_sales_details` | Sales transaction details |

### ERP (Enterprise Resource Planning)

| Source Table | Description |
|---|---|
| `erp_cust_az12` | Additional customer information |
| `erp_loc_a101` | Customer location information |
| `erp_px_cat_g1v2` | Product category information |

---

## ⭐ Data Modeling

The Gold Layer uses a Star Schema consisting of:

### Dimension Tables

- `dim_customers` – Customer attributes and descriptive information.
- `dim_products` – Product attributes and category information.

### Fact Table

- `fact_sales` – Sales transactions and measurable business metrics.

The Star Schema allows efficient analytical queries and supports business reporting.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Relational database management system |
| SQL | Data extraction, transformation, and loading |
| SQL Server Management Studio (SSMS) | Database development and management |
| Git & GitHub | Version control and project documentation |
| Draw.io | Data architecture and database modeling diagrams |

---

## 📁 Project Structure

```text
sql-data-warehouse-project/
│
├── datasets/
│   ├── source_crm/
│   └── source_erp/
│
├── docs/
│   ├── data_architecture.drawio
│   ├── data_catalog.md
│   ├── data_flow.drawio
│   └── naming-conventions.md
│
├── scripts/
│   ├── init_database.sql
│   │
│   ├── bronze/
│   │   ├── ddl_bronze.sql
│   │   └── proc_load_bronze.sql
│   │
│   ├── silver/
│   │   ├── ddl_silver.sql
│   │   └── proc_load_silver.sql
│   │
│   └── gold/
│       └── ddl_gold.sql
│
├── tests/
│
├── README.md
└── LICENSE
```

---

## 🚀 Getting Started

### Prerequisites

Before running the project, ensure you have:

- Microsoft SQL Server installed.
- SQL Server Management Studio (SSMS).
- Git installed.
- Access to the CRM and ERP source datasets.

### Installation

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd sql-data-warehouse-project
```

**3. Open SQL Server Management Studio**

Connect to your SQL Server instance.

**4. Initialize the database**

Execute:

```text
scripts/init_database.sql
```

**5. Create the Bronze Layer**

Execute the Bronze DDL script and load procedure.

**6. Create the Silver Layer**

Execute the Silver DDL script and load procedure.

**7. Create the Gold Layer**

Execute the Gold DDL script to create the analytical views and data model.

*Note: The exact execution order and scripts may vary depending on your implementation.*

---

## 📊 Expected Outcomes

By completing this project, the data warehouse will provide:

- A centralized repository for CRM and ERP data.
- Structured and cleaned datasets.
- Automated SQL-based ETL processes.
- Improved data quality and consistency.
- A Star Schema optimized for analytical queries.
- Business-ready data for reporting and decision-making.

---

## 📚 Learning Outcomes

This project provides practical experience in:

- SQL Data Warehousing.
- ETL Pipeline Development.
- Database Design and Architecture.
- Data Cleaning and Transformation.
- Stored Procedures.
- Medallion Architecture.
- Star Schema and Dimensional Modeling.
- Database Documentation.
- Git Version Control.

---

## 🙏 Acknowledgements

This project is inspired by the SQL Data Warehouse course and project walkthrough by **Data With Baraa**.

Original project tutorial:

[From Zero to SQL Data Warehouse Hero – Full SQL Project Walkthrough](https://www.youtube.com/watch?v=9GVqKuTVANE)

Additional learning resources:

- [Data With Baraa](https://www.datawithbaraa.com/)
- [SQL Learning Resources](https://www.datawithbaraa.com/wiki/sql)

---

## 👨‍💻 Author

**Merveille Tolela**

SQL | Data Engineering | Data Warehousing | Analytics

---

*This repository is a hands-on learning project demonstrating the implementation of an end-to-end SQL Data Warehouse using industry-relevant data engineering practices.*

