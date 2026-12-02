# Bike Lakehouse Analytics

### End-to-End Data Engineering and Business Intelligence using Databricks

## 1. Project Overview

Bike Lakehouse Analytics is an end-to-end data engineering and business intelligence project built using the Databricks Lakehouse platform. The solution implements the Medallion Architecture to ingest, process, transform and organise raw data into structured, analytics-ready datasets.

The project demonstrates a complete data engineering workflow, from raw data ingestion through multi-layer ETL processing to dimensional modelling and interactive business intelligence dashboards.

The primary objective is to transform bike sales data into meaningful business insights that support data-driven decision-making.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Lakehouse platform and data processing |
| Apache Spark | Distributed data processing |
| PySpark | Data transformation and ETL development |
| Spark SQL | Data querying and analytical transformations |
| Delta Lake | Reliable data storage |
| Databricks Jobs & Pipelines | ETL orchestration |
| Databricks AI/BI | Dashboard development and visualisation |
| Git & GitHub | Version control and source management |

## 3. Solution Architecture

The project follows the Medallion Architecture, organising data into three progressive layers: Bronze, Silver and Gold.

### Architecture Overview

![Data Pipeline Architecture](Data_Pipeline.png)

### Bronze Layer – Raw Data Ingestion

The Bronze layer serves as the initial landing zone for source data.

Key responsibilities:
- Ingest raw source datasets into the Lakehouse.
- Preserve source data for downstream processing.
- Establish a structured foundation for subsequent transformations.

### Silver Layer – Data Transformation

The Silver layer focuses on processing and refining the ingested data.

Key responsibilities:
- Data cleaning and standardisation.
- Data type consistency.
- Data transformation and enrichment.
- Preparation of structured datasets for analytical modelling.

### Gold Layer – Business-Ready Data

The Gold layer contains curated, analytics-ready datasets designed for business intelligence and reporting.

The layer follows a dimensional modelling approach, consisting of one central fact table and two supporting dimension tables.

| Table | Description |
|---|---|
| `fact_sales` | Central fact table containing sales and transactional information |
| `dim_customers` | Customer dimension containing customer-related attributes |
| `dim_products` | Product dimension containing product-related attributes |

### Dimensional Data Model

```text
              dim_customers
                    |
                    | 1:N
                    |
                fact_sales
                    |
                    | N:1
                    |
                dim_products
```

The model separates transactional measures from descriptive customer and product attributes, supporting efficient analytical queries.

## 4. ETL Pipeline Orchestration

The ETL workflow is orchestrated using Databricks Jobs & Pipelines, coordinating the sequential execution of the three processing layers.

**Execution Flow:**

```text
Bronze Layer → Silver Layer → Gold Layer
```

### Pipeline Execution

The following screenshot illustrates the configured pipeline workflow and its execution stages.

![Databricks Pipeline Execution Timeline](Data%20Pipeline%20Timeline.png)

This orchestration provides a structured approach to managing dependencies and executing the data transformation workflow.

## 5. Business Intelligence and Analytics

The project includes a Databricks AI/BI dashboard built on top of the Gold-layer datasets.

The dashboard provides business users with a consolidated view of sales performance through key performance indicators, trends and interactive visualisations.

### Dashboard Overview

![Bike Lakehouse Analytics Dashboard](Dashboard.png)

### Key Performance Indicators

| KPI | Business Purpose |
|---|---|
| Total Revenue | Evaluates overall sales performance |
| Total Orders | Measures order volume |
| Units Sold | Tracks product sales volume |
| Average Order Value | Evaluates average transaction value |
| Total Customers | Measures customer base |

### Analytical Visualisations

| Visualisation | Chart Type | Business Objective |
|---|---|---|
| Monthly Revenue Trend | Line Chart | Analyse revenue trends over time |
| Customer Segmentation by Gender | Pie Chart | Understand customer demographics |
| Revenue by Product Category | Horizontal Bar Chart | Identify high-performing categories |
| Top 10 Products by Revenue | Horizontal Bar Chart | Identify leading products |
| Revenue by Country | Horizontal Bar Chart | Compare geographical sales performance |

### Interactive Filters

The dashboard supports interactive filtering to enable business users to explore data across different dimensions:

- Order Date
- Product Category
- Product Line

## 6. Repository Structure

```text
bike_lakehouse_analytics/
│
├── Bike_Lakehouse/
│   └── ETL notebooks and Lakehouse implementation
│
├── Bike Lakehouse Analysis.lvdash.json
│   └── Databricks AI/BI dashboard definition
│
├── Dashboard.png
│   └── Dashboard screenshot
│
├── Data_Pipeline.png
│   └── Pipeline architecture
│
├── Data Pipeline Timeline.png
│   └── Pipeline execution timeline
│
└── README.md
    └── Project documentation
```

## 7. Getting Started

### Prerequisites

- Access to a Databricks workspace.
- Databricks compute or serverless execution access.
- Access to the project's source datasets.
- GitHub account for repository management.

### Installation and Setup

**Step 1: Clone the repository**

```bash
git clone https://github.com/mo-salman-xo/bike_lakehouse_analytics.git

cd bike_lakehouse_analytics
```

**Step 2: Import the project into Databricks**

Import the repository into your Databricks workspace using Databricks Git folders.

**Step 3: Configure the Lakehouse**

Ensure the required catalog and schemas are configured.

The Gold layer contains the following analytical tables:

```sql
workspace.gold.fact_sales
workspace.gold.dim_customers
workspace.gold.dim_products
```

**Step 4: Execute the ETL workflow**

Execute the data processing workflow in the following sequence:

1. Bronze – Raw data ingestion.
2. Silver – Data cleaning and transformation.
3. Gold – Dimensional modelling and analytical data preparation.

**Step 5: Explore the dashboard**

Once the Gold-layer tables are populated, open the Databricks AI/BI dashboard to explore the business metrics and visualisations.

## 8. Project Objectives and Learning Outcomes

This project demonstrates practical implementation of:

- Medallion Architecture and Lakehouse design.
- End-to-end ETL pipeline development.
- Distributed data processing using Apache Spark.
- Data transformation using PySpark and Spark SQL.
- Delta Lake-based data storage.
- Dimensional modelling and analytical data preparation.
- Workflow orchestration using Databricks Jobs & Pipelines.
- Business intelligence and dashboard development.
- Git-based version control and project management.

## 9. Author

**Mohammad Salman Ali**

Technology Consulting | Data Engineering

[GitHub Profile](https://github.com/mo-salman-xo)

---

*Developed using Databricks to demonstrate an end-to-end Lakehouse data engineering and business intelligence solution.*
