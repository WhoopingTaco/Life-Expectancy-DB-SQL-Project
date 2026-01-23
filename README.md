# Life Expectancy & Healthy Life Expectancy SQL Database (MySQL)

## Project Overview

This project demonstrates the design and implementation of a **fully normalised relational SQL database** built from multiple loosely structured CSV files containing global life expectancy and healthy life expectancy (HALE) data.

The source data consists of overlapping indicators, inconsistent geographic granularity (countries and regions), and vague attribute definitions — a realistic representation of public and operational datasets. The goal of this project was to **transform ambiguous, flat-file data into a clean, reliable relational database** suitable for analytical querying and reporting.

---

## Data Sources

The database is constructed from five CSV files covering:

- Life expectancy at birth by country  
- Life expectancy at birth by WHO region  
- Healthy life expectancy (HALE) at birth  
- Comparative HALE and life expectancy metrics  
- Percentage contribution of HALE to total life expectancy  

Each file includes combinations of:
- Location (country or region)
- Time period (year)
- Indicator type
- Demographic dimension (e.g. sex)
- Numeric life expectancy measures

---

## Database Design & Normalisation

A key focus of this project is **relational modelling and data integrity**, not simply data storage.

- Designed schemas following **Third Normal Form (3NF)** to minimise redundancy and ensure consistency  
- Identified **functional dependencies** across attributes to guide schema design  
- Implemented **primary keys, foreign keys, and composite keys** to enforce relational structure  
- Applied **NOT NULL and uniqueness constraints** to maintain data quality  
- Used a **unified location entity** to support both country- and region-level data within a consistent model  

This design enables accurate joins, aggregation, and analytical querying across datasets that were originally siloed and inconsistently defined.

---

## Data Ingestion

- Parsed and cleaned raw CSV files  
- Loaded structured data into MySQL tables in accordance with the designed schema  
- Ensured referential integrity during data insertion  

---

## Analytical Use Cases

The resulting database supports analytical queries such as:

- Comparing life expectancy and HALE across locations and time periods  
- Analysing the proportion of healthy life expectancy within total life expectancy  
- Aggregating metrics at country and regional levels  
- Supporting downstream analysis, reporting, or visualisation workflows  

By imposing relational structure, this database enables insights that would be difficult or error-prone using flat files alone.

---

## Tools & Technologies

- **MySQL**
- SQL (schema design, constraints, relational querying)
- CSV parsing and data loading

---

## Why This Project Matters

Public and operational datasets are often delivered as loosely structured CSV files with limited documentation.  
This project reflects a common real-world data analyst task: **imposing structure, enforcing integrity, and preparing obscure data with existing domain knowledge as the background so it can be trusted for analysis and decision-making**.
