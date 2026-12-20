# Adventure Works Data Engineering Project

Welcome to the **Data Pipeline Project** repository!

This project represents my first end-to-end data engineering implementation, where I developed a cloud-based data pipeline using Microsoft Azure services.

## Project Objective
The objective was to build a data pipeline that ingests, stores, transforms, and prepares data for analytical reporting using the Adventure Works dataset obtained from Kaggle.

The project follows a three-phase approach, using a Medallion Architecture to organise the data processing workflow:
- **Bronze Layer** – Data Ingestion: Raw data is ingested using Azure Data Factory.
- **Silver Layer** – Data Transformation: Data is transformed using Azure Databricks and PySpark.
- **Gold Layer** – Data Serving and visualisation: Azure Synapse Analytics creates schemas and views for reporting, while Power BI provides data visualisation.

The solution demonstrates how different Azure services can work together to build a scalable data pipeline.

### Project practical experience:
- Cloud data ingestion and orchestration.
- Data lake architecture and data storage.
- Data transformation using Azure Databricks.
- SQL-based data serving using Azure Synapse Analytics.
- Data visualisation using Power BI.

### Architecture Overview
<img width="800" height="350" alt="ArchitectureDiagram" src="https://github.com/user-attachments/assets/e651d034-0223-4729-8810-5c5c9c6fc0b5" />

### Technology Stack
-**Kaggle**: Source of Adventure Works dataset
- **API**: Source data loading
- **Azure Data Factory**: Data ingestion and pipeline orchestration
- **Azure Data Lake Storage**: Data storage
- **Azure Databricks & PySpark**: Data transformation and processing
- **Azure Synapse Analytics**: SQL schema and view creation
- **Power BI**: Data visualisation and reporting

Hi my name is Tinny Matsi and this is my first data engineering project.

Project credit: **Ansh Lamba**
