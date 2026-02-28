# Escape Away Baths – Datamart Documentation

This wiki documents the design, architecture, and development standards for the Escape Away Baths Analytics environment.

---

## 📌 Project Overview

This project simulates a production-grade analytics implementation for a small consumer goods company.

The goal is to design:

- A dimensional (star / snowflake schema) data model
- Raw → Clean ETL framework
- Fact and dimension loading procedures
- BI-ready reporting views
- Defined business KPIs

---

## 🏗 Architecture Layers

### 1️⃣ Raw Layer
- Ingested source data (CSV / mock source systems)
- No transformations
- Mirrors source structure

### 2️⃣ Clean Layer
- Standardized formats
- Data type corrections
- Deduplicated records
- Surrogate key preparation

### 3️⃣ Dimensional Layer
- Conformed dimensions
- Fact tables at defined grain
- Star schema relationships

### 4️⃣ Reporting Layer
- Aggregated reporting views
- KPI calculations
- BI-tool optimized datasets

---

## 📊 Core Business Questions

- What are monthly and seasonal revenue trends?
- Which products drive the highest margin?
- What is customer repeat purchase behavior?
- What channels generate the highest conversion?
- What inventory risks exist?

---

## 📁 Documentation Sections

- [Data Dictionary](Data-Dictionary)
- [Dimensional Model](Dimensional-Model)
- [Fact Tables](Fact-Tables)
- [ETL Framework](ETL-Framework)
- [KPI Definitions](KPI-Definitions)
- [BI Layer](BI-Layer)

---

This project is structured to reflect enterprise data engineering standards and best practices.