# 🏥 Hospital Patient Data Analysis & Reporting Project

> A comprehensive data analytics solution designed to transform raw hospital patient data into meaningful insights — enabling smarter clinical decisions, improved patient outcomes, and efficient healthcare reporting.

---

## 📌 Project Overview

This project focuses on the **end-to-end analysis and reporting of hospital patient data**. Raw patient records from multiple hospital departments are collected, cleaned, and analyzed to uncover key trends in patient demographics, diagnoses, treatment patterns, and hospital performance metrics.

The final output is an interactive **Power BI dashboard** that empowers hospital administrators, clinicians, and analysts to explore patient data visually — without needing to write a single query.

### Key Objectives

- Centralize and standardize patient data from various hospital sources
- Identify patterns in patient admissions, diagnoses, and treatments
- Generate reliable reports for hospital management and healthcare audits
- Enable data-driven decisions to improve patient care quality

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Database** | Microsoft SQL Server | Storing and querying structured patient data |
| **Query Language** | SQL (T-SQL) | Data extraction, transformation, and aggregation |
| **BI & Visualization** | Power BI | Interactive dashboards and reporting |
| **Data Format** | CSV / Excel | Raw data source files |

---

## 🗂️ Project Structure

```
hospital-analytics/
│
├── data/
│   ├── raw/                  # Original unprocessed patient data files
│   └── cleaned/              # Cleaned and processed datasets
│
├── sql/
│   ├── schema.sql            # Database schema definitions
│   ├── data_cleaning.sql     # SQL scripts for cleaning and transformation
│   └── queries/              # Analytical SQL queries
│
├── powerbi/
│   └── hospital_report.pbix  # Power BI dashboard file
│
└── README.md
```

---

## 🧹 Data Cleaning Process

Raw hospital data is often incomplete, inconsistent, or improperly formatted. The following steps were applied to ensure the data is reliable before any analysis.

### Step 1 — Identifying Missing Values

Before any transformation, all tables were audited for NULL or blank values across critical columns.

```sql
-- Identify missing values across key patient fields
SELECT
    COUNT(*) AS total_records,
    SUM(CASE WHEN patient_name IS NULL THEN 1 ELSE 0 END)    AS missing_name,
    SUM(CASE WHEN age IS NULL THEN 1 ELSE 0 END)             AS missing_age,
    SUM(CASE WHEN diagnosis IS NULL THEN 1 ELSE 0 END)       AS missing_diagnosis,
    SUM(CASE WHEN admission_date IS NULL THEN 1 ELSE 0 END)  AS missing_admission_date,
    SUM(CASE WHEN discharge_date IS NULL THEN 1 ELSE 0 END)  AS missing_discharge_date
FROM patients;
```

### Step 2 — Handling Missing Values

Missing values were handled based on their context and importance:

- **Non-critical fields** (e.g., secondary phone number): filled with a default placeholder `'N/A'`
- **Numerical fields** (e.g., age, lab results): filled with the **column average** where appropriate
- **Critical fields** (e.g., diagnosis, patient ID): records with missing values were **flagged and excluded** from primary reporting

```sql
-- Fill missing age with average age
UPDATE patients
SET age = (SELECT AVG(age) FROM patients WHERE age IS NOT NULL)
WHERE age IS NULL;

-- Flag records with missing diagnosis
ALTER TABLE patients ADD data_quality_flag VARCHAR(50);

UPDATE patients
SET data_quality_flag = 'Missing Diagnosis'
WHERE diagnosis IS NULL OR diagnosis = '';
```

### Step 3 — Standardizing Data Formats

Date fields and categorical values were standardized to maintain consistency across reports.

```sql
-- Standardize date format
UPDATE patients
SET admission_date = CONVERT(DATE, admission_date, 103)
WHERE ISDATE(admission_date) = 1;

-- Standardize gender values
UPDATE patients
SET gender = CASE
    WHEN LOWER(gender) IN ('m', 'male')   THEN 'Male'
    WHEN LOWER(gender) IN ('f', 'female') THEN 'Female'
    ELSE 'Unknown'
END;
```

### Step 4 — Final Cleaned View

A cleaned view was created in SQL Server to serve as the single source of truth for Power BI.

```sql
CREATE VIEW vw_clean_patients AS
SELECT
    patient_id,
    patient_name,
    age,
    gender,
    diagnosis,
    admission_date,
    discharge_date,
    DATEDIFF(DAY, admission_date, discharge_date) AS length_of_stay
FROM patients
WHERE data_quality_flag IS NULL;
```

---

## 📊 Power BI Dashboard
### Dashboard Preview
<img src="Hospital Data Analytics System SQL Project/Screenshot 2026-05-21 122213.png" alt="Hospital Power BI Dashboard" width="600">

The Power BI report connects directly to the SQL Server cleaned view and includes:

- **Patient Overview** — total admissions, discharges, and active patients
- **Demographics Analysis** — age groups, gender distribution
- **Diagnosis Trends** — most common diagnoses over time
- **Length of Stay** — average stay duration by department
- **Monthly Admissions** — time-series trend analysis
- **Data Quality Report** — flagged records summary

### Connecting Power BI to SQL Server

1. Open Power BI Desktop
2. Click **Get Data → SQL Server**
3. Enter your server name and database
4. Select the `vw_clean_patients` view
5. Click **Load** and begin building visuals

---

## ⚙️ How to Run

### 1. Set Up the Database

```sql
-- Run in SQL Server Management Studio (SSMS)
-- Step 1: Create the database
CREATE DATABASE HospitalDB;

-- Step 2: Run schema setup
-- Execute: sql/schema.sql

-- Step 3: Import raw data (CSV import via SSMS or BULK INSERT)

-- Step 4: Run cleaning scripts
-- Execute: sql/data_cleaning.sql
```

### 2. Open Power BI Report

- Open `powerbi/hospital_report.pbix` in Power BI Desktop
- Update the data source connection to point to your SQL Server
- Click **Refresh** to load the latest data

---

## 📈 Key Insights Enabled

- Track which diagnoses are most frequent across departments
- Monitor patient admission and discharge trends month-over-month
- Identify data quality issues proactively before they impact reporting
- Compare average length of stay across wards to optimize bed management

---

## 👤 Author

**[Your Name]**
Data Analyst | Healthcare Analytics
📧 your.email@example.com

---

## 📄 License

This project is intended for internal hospital use only. All patient data used during development is anonymized and complies with applicable healthcare data privacy regulations.
