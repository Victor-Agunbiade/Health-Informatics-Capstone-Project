# Health-Informatics-Capstone-Project
## Check Out My Public Dash Board! "Sky Mountain Health: Emergency Department Operations Dashboard"
https://app.powerbi.com/reportEmbed?reportId=796353ff-3a9e-4375-9395-e577866d8614&autoAuth=true&ctid=a8edc49a-41f1-4c69-9768-a7f6d7c3b8c3&actionBarEnabled=true

# Sky Mountain Health Emergency Department Analytics Platform

![Python](https://img.shields.io/badge/Python-3.11-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Healthcare Analytics](https://img.shields.io/badge/Healthcare-Analytics-green)

A healthcare analytics platform designed to simulate a real-world emergency department data workflow. The project combines data engineering, machine learning, and business intelligence to transform raw discharge data into operational insights and predictive analytics.

---

## Table of Contents

- [Overview](#overview)
- [Project Objectives](#project-objectives)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Database Design](#database-design)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [PostgreSQL Setup](#postgresql-setup)
- [Running the Project](#running-the-project)
- [ETL Pipeline](#etl-pipeline)
- [Machine Learning Pipeline](#machine-learning-pipeline)
- [Prediction Outputs](#prediction-outputs)
- [Power BI Integration](#power-bi-integration)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Overview

The **Sky Mountain Health Emergency Department Analytics Platform** is an end-to-end healthcare analytics solution built to demonstrate real-world data engineering and health informatics workflows.

The project simulates an Emergency Department (ED) environment where discharge events are collected, transformed into a PostgreSQL data warehouse, analyzed using machine learning, and visualized through Power BI dashboards.

This project demonstrates practical applications of:

- Healthcare Data Engineering
- Health Informatics
- ETL Automation
- Database Design
- Machine Learning
- Predictive Analytics
- Business Intelligence
- Power BI Reporting

---

## Project Objectives

- Automate emergency department data ingestion
- Maintain a dimensional data warehouse
- Monitor discharge turnaround time (TAT)
- Generate predictive discharge analytics
- Support operational decision making
- Visualize operational KPIs in Power BI

---

## System Architecture

```mermaid
flowchart TD

A[Raw ER CSV Data]
--> B[Python ETL Pipeline]

B --> C[PostgreSQL Data Warehouse]

C --> D[Analytics Queries]

C --> E[Machine Learning Pipeline]

E --> F[Predicted Discharge TAT]

F --> G[Prediction CSV Export]

F --> H[Prediction Table]

H --> I[Power BI Dashboard]
```

---

## Repository Structure

```text
SkyMountainHealth-Analytics/
│
├── data/
│   ├── raw/
│   │   └── SkyMountainERData.csv
│   │
│   └── processed/
│       └── SkyMountainHealth_predictions.csv
│
├── scripts/
│   ├── etl_load_postgres.py
│   └── predict_discharge_tat.py
│
├── sql/
│   ├── schema/
│   ├── dimensions/
│   └── views/
│
├── dashboards/
│   └── SkyMountainHealth.pbix
│
├── images/
│
├── README.md
│
└── requirements.txt
```

---

## Database Design

The project utilizes a dimensional model optimized for reporting and analytics.

### Fact Table

#### fact_discharge_event

Stores discharge events and turnaround time metrics.

| Column | Description |
|----------|----------|
| discharge_event_id | Unique discharge event |
| patient_id | Patient reference |
| nurse_unit_id | Nurse unit reference |
| provider_id | Ordering provider |
| nurse_id | Discharge nurse |
| encounter_type_id | Encounter classification |
| disposition_id | Discharge disposition |
| room_number | Exam room |
| discharge_order_datetime | Discharge order timestamp |
| discharge_datetime | Actual discharge timestamp |
| discharge_tat_minutes | Turnaround time |

### Dimension Tables

#### dim_patient

Patient reference information.

#### dim_provider

Provider responsible for discharge orders.

#### dim_nurse

Nurse documenting discharge summaries.

#### dim_nurse_unit

Emergency Department treatment area.

#### dim_encounter_type

Encounter classification.

#### dim_disposition

Final patient disposition.

Examples include:

- Routine to Home
- Against Medical Advice (AMA)
- Transfer
- Eloped

---

## Technology Stack

### Database

- PostgreSQL
- pgAdmin 4

### Programming

- Python

### Python Packages

- pandas
- numpy
- psycopg
- SQLAlchemy
- scikit-learn
- matplotlib
- seaborn

### Analytics

- Machine Learning
- Predictive Modeling
- Statistical Analysis

### Reporting

- Microsoft Power BI

---

## Installation

### Prerequisites

Install the following software:

- PostgreSQL 15+
- pgAdmin 4
- Python 3.10+
- Power BI Desktop

---

### Clone the Repository

```bash
git clone https://github.com/yourusername/SkyMountainHealth-Analytics.git

cd SkyMountainHealth-Analytics
```

---

### Create Virtual Environment

#### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

#### Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

---

### Install Dependencies

```bash
pip install pandas numpy psycopg sqlalchemy scikit-learn matplotlib seaborn
```

Or install from a requirements file:

```bash
pip install -r requirements.txt
```

Example requirements.txt

```text
pandas
numpy
psycopg
sqlalchemy
scikit-learn
matplotlib
seaborn
```

---

## PostgreSQL Setup

Create the database:

```sql
CREATE DATABASE SkyMountainHealth;
```

Create the project schema:

```sql
CREATE SCHEMA skyhealth_er;
```

Execute the SQL scripts that build the dimension and fact tables.

---

## Running the Project

The project is executed in two phases.

### Phase 1 - ETL Pipeline

Load source data into PostgreSQL.

#### Input

```text
SkyMountainERData.csv
```

#### Run

```bash
python etl_load_postgres.py
```

This process will:

1. Validate the CSV structure
2. Load a staging table
3. Populate dimension tables
4. Insert fact records
5. Prevent duplicate event records

Expected output:

```text
Rows and columns: (2000, 11)

nurse unit: 5 new row(s)
patient: 2000 new row(s)
provider: 15 new row(s)
nurse: 20 new row(s)

Fact table: 2000 new row(s) inserted
```

---

### Phase 2 - Predictive Analytics

Train the machine learning model and create predictions.

#### Run

```bash
python predict_discharge_tat.py
```

The script will:

1. Query historical discharge events
2. Engineer predictive features
3. Train a Random Forest model
4. Evaluate performance
5. Export prediction data
6. Update PostgreSQL prediction tables

---

## ETL Pipeline

### Script

```text
ETLEngine.SkyMountainHealth.py
```

### Workflow

```mermaid
flowchart TD

A[CSV Source Data]
--> B[Staging Table]

B --> C[Dimension Tables]

C --> D[Fact Table]

D --> E[PostgreSQL Warehouse]
```

Key capabilities:

- Data validation
- Patient lookup validation
- Datetime standardization
- Dimension table loading
- Fact table insertion
- Duplicate prevention

---

## Machine Learning Pipeline

### Script

```text
ETLEngine.SkyMountainAnalysis.py
```

### Target Variable

```text
discharge_tat_minutes
```

### Feature Engineering

#### Temporal Features

- Hour Sin
- Hour Cos
- Day Sin
- Day Cos
- Month
- Shift

#### Operational Features

- Room Number
- Nurse Unit
- Provider
- Encounter Type

---

### Shift Categories

| Shift | Hours |
|---------|---------|
| Day | 07:00 - 14:59 |
| Evening | 15:00 - 22:59 |
| Overnight | 23:00 - 06:59 |

---

### Machine Learning Model

```python
RandomForestRegressor(
    n_estimators=300,
    max_depth=8,
    min_samples_leaf=5,
    criterion="absolute_error"
)
```

---

### Example Performance Metrics

```text
Median-baseline MAE: 106.01 minutes

Random-forest MAE: 104.57 minutes

Improvement: 1.44 minutes

RMSE: 151.22 minutes
```

---

## Prediction Outputs

### CSV Export

```text
SkyMountainHealth_predictions.csv
```

Generated fields:

- discharge_event_id
- room_number
- provider_name
- nurse_unit_name
- actual_tat_minutes
- predicted_tat_minutes
- absolute_error_minutes

---

### PostgreSQL Prediction Table

```sql
skyhealth_er.prediction_board Metrics

- Average Discharge TAT
- Longest TAT Events
- Provider Performance
- Nurse Unit Performance
- Encounter Type Analysis
- Predicted vs Actual TAT
- Prediction Error Tracking

---

## Dashboard Screenshots

> Add screenshots here after exporting visuals from Power BI.

Example:

```markdown
images/dashboard_overview.png

images/provider_analysis.png

images/prediction_results.png
```

---

## Future Enhancements

- [x] PostgreSQL Data Warehouse
- [x] Automated ETL Pipeline
- [x] Predictive Analytics Pipeline
- [x] Power BI Dashboard
- [ ] Feature Importance Analysis
- [ ] Automated Scheduling
- [ ] Docker Deployment
- [ ] Cloud Hosting
- [ ] HL7/FHIR Integration
- [ ] Real-Time Healthcare Analytics

---

## Author

**Victor Agunbiade**

Health Informatics | Healthcare Analytics | Data Engineering | Business Intelligence

This project was developed as a portfolio demonstration of healthcare analytics, data engineering, machine learning, and business intelligence concepts using a simulated Emergency Department operational dataset.

---

## License

This project is intended for educational and portfolio demonstration purposes only.

The healthcare data contained in this repository is synthetic and does not contain protected health information (PHI).
