
## 1. Project Overview

The DHIS2 – Apache Superset Dashboard Project is designed to support health information data management, analysis, and visualization through an integrated data workflow.

The project uses DHIS2 as the primary source of health information data. Datasets are downloaded from DHIS2 in CSV format, imported into a SQL database, cleaned, validated, and transformed using SQL queries. The processed datasets are then connected to Apache Superset for interactive dashboard development and reporting.

The project aims to improve routine health data analysis, strengthen data quality, monitor health program performance, and support evidence-based decision-making.

## 2. Project Objectives

- Extract health information datasets from DHIS2 in CSV format.
- Import downloaded CSV files into a SQL database.
- Clean and standardize datasets using SQL.
- Validate data completeness, consistency, and accuracy.
- Transform and aggregate datasets for analysis.
- Connect cleaned SQL tables or views to Apache Superset.
- Develop interactive health information dashboards.
- Support routine monitoring and performance reporting.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| DHIS2 | Primary health information data source |
| CSV | Data export and exchange format |
| SQL / MySQL | Data cleaning, transformation, and storage |
| Python | Supporting automation and data processing where needed |
| Apache Superset | Data visualization and dashboard development |
| Docker | Superset deployment and container management |
| Git & GitHub | Version control and project documentation |
| Visual Studio Code | Development environment |
| Ubuntu | Development environment |
