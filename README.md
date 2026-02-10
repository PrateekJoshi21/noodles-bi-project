# Noodles Crypto Analytics

## Overview
Noodles Crypto Analytics is an end-to-end data analytics project that demonstrates how raw cryptocurrency JSON data can be transformed into a structured data warehouse and visualized using Power BI. The project follows modern data engineering practices including layered architecture, ETL pipelines, star schema modeling, aggregation tables, and business-ready dashboards.

This project was built as part of a multi-task data engineering assignment (Tasks 1–9).

## What This Project Contains

### Data Source
- Raw cryptocurrency data in JSON format
- Includes currency metadata, pricing, and market information

### ETL & Orchestration
- Python-based ETL pipeline using pandas
- Data quality checks and basic validation
- Logging and error handling
- Scripts to load data into staging and core tables

### Data Warehouse
- SQL-based data warehouse (SQL Server / PostgreSQL / SQLite)
- Staging layer for minimal transformations
- Core layer using star schema (dimensions and facts)
- Aggregation tables for optimized reporting

### Analytics & Reporting
- Power BI dashboards built on aggregation tables
- Interactive reports for analysis and insights

### Documentation
- Data dictionary (Excel)
- Technical runbook
- Architecture and flow diagrams
- Clear folder structure for submission and review

## Folder Structure (High Level)

- `data/` – Raw and processed data files  
- `scripts/` – Python ETL and orchestration scripts  
- `sql/` – SQL scripts for tables and transformations  
- `reports/` – Power BI dashboards  
- `docs/` – Data dictionary, runbook, and documentation  
- `logs/` – ETL execution logs  

## Key Technologies Used
- Python (pandas)
- SQL (SQL Server / PostgreSQL / SQLite)
- Power BI
- Git & GitHub

## Purpose
The goal of this project is to showcase practical data engineering skills including ETL design, data modeling, analytics layer creation, and professional documentation suitable for real-world analytics projects.
