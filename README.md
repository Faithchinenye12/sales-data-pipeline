# End-to-End Cloud Data Pipeline on Azure

This project demonstrates a complete, end-to-end data engineering pipeline built on the Microsoft Azure cloud platform. The pipeline ingests raw NYC Yellow Taxi trip data, processes it using Azure Databricks, and orchestrates the entire workflow with Azure Data Factory.

## Project Architecture

The pipeline utilizes the following Azure services:

*   **Azure Data Lake Storage Gen2:** Serves as the central data lake for storing raw (Bronze) and processed (Silver) data.
*   **Azure Databricks:** Provides a powerful Apache Spark environment for large-scale data transformation and cleaning.
*   **Azure Data Factory:** Acts as the orchestrator, scheduling and automating the execution of the Databricks notebook.

![Architecture Diagram](https://i.imgur.com/your-diagram-image.png  )

## ETL Process

1.  **Extract:** A Databricks notebook downloads raw Parquet data into the `raw` container of the data lake.
2.  **Transform:** A Spark job within the notebook reads the raw data, selects relevant columns, renames them to a consistent format, adds date-based partitioning columns (`year`, `month`, `day`), and filters out invalid records.
3.  **Load:** The cleaned, transformed DataFrame is written back to the `processed` container in the data lake, partitioned by year, month, and day for efficient querying.

## How to Run

1.  **Infrastructure:** The core infrastructure (Resource Group, Data Lake, Databricks, ADF) can be deployed using the Azure CLI.
2.  **Configuration:** The Databricks notebook (`01-Bronze-to-Silver-Transformation.py`) contains the full ETL logic.
3.  **Orchestration:** The Azure Data Factory pipeline (`pipeline1`) is configured to run this notebook. It can be triggered manually or set to run on a schedule.

## Skills Demonstrated

*   **Cloud Infrastructure:** Provisioning and managing core Azure data services (ADLS, Databricks, ADF).
*   **Data Transformation:** Using PySpark in Databricks to clean, enrich, and transform large datasets.
*   **ETL/ELT Pipelines:** Designing and implementing a full data pipeline from ingestion to loading.
*   **Orchestration:** Automating data workflows using Azure Data Factory.
*   **Data Modeling:** Partitioning data for performance optimization.
