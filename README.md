# SQL Server Data Warehouse & Analytics Project

[![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/en-us/sql-server)
[![T-SQL](https://img.shields.io/badge/Language-T--SQL-0078D4?style=for-the-badge)](https://learn.microsoft.com/en-us/sql/t-sql/language-reference)
[![Docker](https://img.shields.io/badge/Docker-Supported-2496ED?style=for-the-badge&logo=docker&logoColor=white)](00_setup/mac-docker/docker-compose.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge)](LICENSE)

An end-to-end **SQL Server Data Warehouse** implementing the **Medallion Architecture (Bronze, Silver, Gold)** to consolidate raw CRM and ERP datasets into a clean, business-ready **Star Schema** for analytical reporting and business intelligence.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Data Sources & ETL Pipeline](#data-sources--etl-pipeline)
- [Gold Layer Star Schema](#gold-layer-star-schema)
- [Getting Started](#getting-started)
- [Data Quality Validation](#data-quality-validation)
- [Documentation](#documentation)
- [License & Attribution](#license--attribution)

---

## Architecture Overview

The warehouse separates ingestion, transformation, and business modeling into three progressive layers inside the `DataWarehouse` database:

![Data Architecture](02_docs/data_architecture.png)

| Layer | Schema | Object Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Bronze** | `bronze` | Tables | Raw data ingested as-is from CRM and ERP CSV files via `BULK INSERT` (`bronze.load_bronze`). |
| **Silver** | `silver` | Tables | Cleansed, deduplicated, standardized, and normalized records enriched with `dwh_create_date` (`silver.load_silver`). |
| **Gold** | `gold` | Views | Business-aligned **Star Schema** (`dim_customers`, `dim_products`, `fact_sales`) ready for BI and SQL analytics. |

---

## Project Structure

```text
sql-data-warehouse-project/
├── 00_setup/
│   ├── SETUP GUIDE - read me first.pdf    # Windows & macOS SQL Server setup guide
│   └── mac-docker/
│       ├── docker-compose.yml             # SQL Server 2022 Docker container definition
│       └── start.command                  # One-click macOS Docker startup & dataset copy script
├── 01_datasets/
│   ├── source_crm/                        # CRM source extracts (cust_info, prd_info, sales_details)
│   └── source_erp/                        # ERP source extracts (CUST_AZ12, LOC_A101, PX_CAT_G1V2)
├── 02_docs/
│   ├── data_architecture.png              # Medallion architecture diagram
│   ├── data_flow.png                      # End-to-end data lineage diagram
│   ├── data_integration.png               # CRM & ERP integration diagram
│   ├── data_model.png                     # Gold layer Star Schema diagram
│   ├── ETL.png                            # ETL workflow overview
│   ├── data_catalog.md                    # Column-level Gold layer data dictionary
│   ├── naming_conventions.md              # Schema, table, column, and procedure standards
│   ├── requirements.md                    # Engineering and BI requirements
│   ├── data_layers.pdf                    # Layer design reference
│   ├── Project_Notes_Sketches.pdf         # Architecture and design sketches
│   └── Project_Requirements.pdf           # One-page project specification
├── 03_scripts/
│   ├── init_database.sql                  # Recreates 'DataWarehouse' DB and bronze/silver/gold schemas
│   ├── bronze/
│   │   ├── ddl_bronze.sql                 # Bronze table definitions
│   │   └── proc_load_bronze.sql           # Stored procedure: bronze.load_bronze
│   ├── silver/
│   │   ├── ddl_silver.sql                 # Silver table definitions
│   │   └── proc_load_silver.sql           # Stored procedure: silver.load_silver
│   └── gold/
│       └── ddl_gold.sql                   # Gold views (dim_customers, dim_products, fact_sales)
├── 04_tests/
│   ├── quality_checks_silver.sql          # Data integrity & standardization checks for Silver
│   └── quality_checks_gold.sql            # Surrogate key & referential integrity checks for Gold
├── .gitignore
├── LICENSE
└── README.md
```

---

## Data Sources & ETL Pipeline

### Source Datasets (`01_datasets/`)

- **CRM (`source_crm/`)**: `cust_info.csv`, `prd_info.csv`, `sales_details.csv`
- **ERP (`source_erp/`)**: `CUST_AZ12.csv`, `LOC_A101.csv`, `PX_CAT_G1V2.csv`

### Key Silver Transformations (`silver.load_silver`)

- **Customer Cleansing (`silver.crm_cust_info`)**: Deduplicates customers using `ROW_NUMBER()` by latest `cst_create_date`, trims whitespace, and normalizes marital status (`S`/`M` to `Single`/`Married`) and gender (`F`/`M` to `Female`/`Male`, fallback `'n/a'`).
- **Product Normalization (`silver.crm_prd_info`)**: Splits `prd_key` into `cat_id` (formatted to match ERP categories) and `prd_key`, replaces `NULL` costs with `0`, maps product line codes (`M`, `R`, `S`, `T`), and derives `prd_end_dt` using `LEAD(prd_start_dt) - 1`.
- **Sales Validation (`silver.crm_sales_details`)**: Converts integer `YYYYMMDD` dates (`0` or invalid lengths become `NULL`), recalculates `sls_sales` when missing, non-positive, or inconsistent with `sls_quantity * ABS(sls_price)`, and derives missing/invalid `sls_price`.
- **ERP Enrichment (`silver.erp_cust_az12`, `silver.erp_loc_a101`, `silver.erp_px_cat_g1v2`)**: Strips `'NAS'` prefixes from customer IDs, nullifies future birthdates, normalizes gender and country codes (`DE` -> `Germany`, `US`/`USA` -> `United States`), and removes hyphens from location IDs for clean joins.

---

## Gold Layer Star Schema

The Gold layer exposes analytical views defined in [`03_scripts/gold/ddl_gold.sql`](03_scripts/gold/ddl_gold.sql):

![Star Schema Data Model](02_docs/data_model.png)

- **`gold.dim_customers`**: Combines `silver.crm_cust_info`, `silver.erp_cust_az12`, and `silver.erp_loc_a101`, generating a `customer_key` surrogate key and prioritizing CRM gender with ERP fallback.
- **`gold.dim_products`**: Joins active products (`prd_end_dt IS NULL`) from `silver.crm_prd_info` with category attributes from `silver.erp_px_cat_g1v2`, generating a `product_key` surrogate key.
- **`gold.fact_sales`**: Connects `silver.crm_sales_details` to `gold.dim_products` and `gold.dim_customers` via surrogate keys (`product_key`, `customer_key`) for sales, quantity, price, and date analysis.

---

## Getting Started

### Prerequisites

- **SQL Server** (local Windows installation or SQL Server 2022 via Docker)
- **SSMS** (SQL Server Management Studio) or **Visual Studio Code** with the MSSQL extension
- See [`00_setup/SETUP GUIDE - read me first.pdf`](00_setup/SETUP%20GUIDE%20-%20read%20me%20first.pdf) for detailed installation instructions.

> **macOS / Docker Users:** Run [`00_setup/mac-docker/start.command`](00_setup/mac-docker/start.command) to launch SQL Server 2022 (`localhost:1433`, user `sa`) and copy `01_datasets/` into the container path expected by the Bronze loader.

### Setup & Execution Order

1. **Prepare Dataset Path**: Place `01_datasets/` at `C:\sql\dwh_project\01_datasets\` (or update the six `BULK INSERT` file paths in [`03_scripts/bronze/proc_load_bronze.sql`](03_scripts/bronze/proc_load_bronze.sql)).
2. **Initialize Database & Schemas**:
   Run [`03_scripts/init_database.sql`](03_scripts/init_database.sql) *(warning: drops and recreates `DataWarehouse` if it already exists)*.
3. **Create & Load Bronze Layer**:
   - Execute [`03_scripts/bronze/ddl_bronze.sql`](03_scripts/bronze/ddl_bronze.sql)
   - Execute [`03_scripts/bronze/proc_load_bronze.sql`](03_scripts/bronze/proc_load_bronze.sql)
   - Run:
     ```sql
     EXEC bronze.load_bronze;
     ```
4. **Create & Load Silver Layer**:
   - Execute [`03_scripts/silver/ddl_silver.sql`](03_scripts/silver/ddl_silver.sql)
   - Execute [`03_scripts/silver/proc_load_silver.sql`](03_scripts/silver/proc_load_silver.sql)
   - Run:
     ```sql
     EXEC silver.load_silver;
     ```
5. **Create Gold Views**:
   - Execute [`03_scripts/gold/ddl_gold.sql`](03_scripts/gold/ddl_gold.sql)

---

## Data Quality Validation

After loading the Silver and Gold layers, run the verification scripts in `04_tests/`:

- [`04_tests/quality_checks_silver.sql`](04_tests/quality_checks_silver.sql): Validates primary key uniqueness, unwanted whitespace, standardized domain values, date ordering (`prd_start_dt <= prd_end_dt`, `sls_order_dt <= sls_ship_dt / sls_due_dt`), and `sales = quantity * price` consistency.
- [`04_tests/quality_checks_gold.sql`](04_tests/quality_checks_gold.sql): Verifies surrogate key uniqueness in `gold.dim_customers` and `gold.dim_products` and referential integrity in `gold.fact_sales`.

---

## Documentation

- [Project Requirements](02_docs/requirements.md) ([PDF](02_docs/Project_Requirements.pdf))
- [Gold Layer Data Catalog](02_docs/data_catalog.md)
- [Naming Conventions](02_docs/naming_conventions.md)
- [Data Flow Diagram](02_docs/data_flow.png) · [Data Integration Diagram](02_docs/data_integration.png) · [ETL Diagram](02_docs/ETL.png)

---

## License & Attribution

This project is licensed under the [MIT License](LICENSE).

Original project architecture, datasets, and educational materials by **Baraa Khatib Salkini** ([DataWithBaraa/sql-data-warehouse-project](https://github.com/DataWithBaraa/sql-data-warehouse-project)).
