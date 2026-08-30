# 🏥 Healthcare Analytics – Medical Appointment No-Show Analysis

## 📌 Project Overview

This project focuses on analyzing **medical appointment attendance and no-show behavior** to identify the key factors that contribute to patients missing their scheduled appointments.

Medical appointment no-shows create significant operational challenges for healthcare organizations, including:

* Lost appointment capacity
* Reduced physician utilization
* Increased operational costs
* Longer patient waiting times
* Inefficient resource planning
* Reduced quality of healthcare delivery

The objective of this project is to use **SQL, Tableau, and healthcare analytics techniques** to transform raw appointment data into actionable insights that can help healthcare organizations **reduce no-show rates and improve appointment utilization**.

---

## 🎯 Business Objective

The primary business question is:

> **"What factors are driving medical appointment no-shows, and how can healthcare providers use data to improve appointment attendance?"**

The analysis aims to answer questions such as:

* What is the overall appointment no-show rate?
* Which patient demographics have higher no-show rates?
* Does the waiting time between booking and appointment affect attendance?
* Are certain age groups more likely to miss appointments?
* Does receiving an SMS reminder reduce no-shows?
* Are no-show rates different across neighborhoods?
* Does having a scholarship or specific health condition influence attendance?
* Which appointment days have the highest no-show rates?
* What patient characteristics are associated with higher no-show probability?
* How can healthcare organizations prioritize high-risk appointments?

---

## 🏥 Business Scenario

Assume this project is being developed for a **large healthcare provider operating multiple clinics**.

The healthcare management team has observed a significant number of patients failing to attend scheduled appointments.

The leadership team wants a BI solution that allows them to:

1. Monitor appointment volumes and attendance.
2. Understand the drivers of no-shows.
3. Identify high-risk patient segments.
4. Compare clinic/neighborhood performance.
5. Evaluate the effectiveness of SMS reminders.
6. Develop strategies to reduce missed appointments.

The Tableau dashboard provides an executive-level view of these KPIs while allowing business users to drill down into patient and appointment characteristics.

---

# 📊 Dataset

The project uses a medical appointment dataset containing information about scheduled appointments, patient demographics, health conditions, and appointment attendance.

### Key fields include:

| Field            | Description                                            |
| ---------------- | ------------------------------------------------------ |
| Patient ID       | Unique patient identifier                              |
| Appointment ID   | Unique appointment/encounter identifier                |
| Scheduled Date   | Date on which appointment was scheduled                |
| Appointment Date | Actual appointment date                                |
| Gender           | Patient gender                                         |
| Age              | Patient age                                            |
| Neighbourhood    | Location/clinic area                                   |
| Scholarship      | Indicates whether patient has scholarship support      |
| Hypertension     | Indicates hypertension condition                       |
| Diabetes         | Indicates diabetes condition                           |
| Alcoholism       | Indicates alcoholism condition                         |
| Handicap         | Indicates disability category                          |
| SMS Received     | Indicates whether an SMS reminder was received         |
| No-Show          | Indicates whether the patient attended the appointment |

---

# 🧹 Data Cleaning & Preparation

Before performing analysis, the raw healthcare data is cleaned and standardized using **MySQL**.

### Major data-cleaning activities

* Removed duplicate patient/appointment records
* Handled NULL and missing values
* Standardized categorical values
* Replaced invalid values such as `?`
* Validated patient identifiers
* Validated appointment identifiers
* Converted date fields into proper date formats
* Created calculated fields for waiting time
* Validated age values
* Standardized gender values
* Created business-friendly dimensions
* Validated appointment and scheduled dates
* Checked referential consistency

### Example transformation

```sql
NULLIF(race, '?')
```

can be used to convert placeholder values into SQL `NULL` values where applicable.

---

# 🗄️ Data Architecture

The project follows a layered healthcare analytics architecture:

```text
Raw Healthcare Dataset
        ↓
Data Ingestion
        ↓
MySQL Healthcare Database
        ↓
Data Cleaning & Transformation
        ↓
Analytical Tables / Views
        ↓
Tableau Data Connection
        ↓
Calculated Fields & KPIs
        ↓
Tableau Dashboards
        ↓
Business Insights
```

---

# 🧩 Data Model

The analytical layer is designed to separate transactional appointment information from reusable patient and reference dimensions.

### Example conceptual model

```text
                 ┌─────────────────┐
                 │  Patient Dim    │
                 │─────────────────│
                 │ Patient ID      │
                 │ Gender          │
                 │ Age             │
                 │ Scholarship     │
                 │ Health Factors  │
                 └────────┬────────┘
                          │
                          │
                          ▼
                 ┌─────────────────┐
                 │ Appointment Fact│
                 │─────────────────│
                 │ Appointment ID  │
                 │ Patient ID      │
                 │ Scheduled Date  │
                 │ Appointment Date│
                 │ SMS Received    │
                 │ No-Show         │
                 │ Waiting Days    │
                 └────────┬────────┘
                          │
             ┌────────────┼────────────┐
             ▼            ▼            ▼
        Date Dim    Location Dim   Other Dimensions
```

---

# 🧮 Key Business Metrics

The Tableau solution focuses on several important healthcare KPIs.

### Total Appointments

```text
COUNTD([Appointment ID])
```

### No-Show Appointments

```text
COUNTD(
    IF [No-Show] = 'Yes'
    THEN [Appointment ID]
    END
)
```

### No-Show Rate

```text
COUNTD(
    IF [No-Show] = 'Yes'
    THEN [Appointment ID]
    END
)
/
COUNTD([Appointment ID])
```

### Attendance Rate

```text
1 - [No-Show Rate]
```

### Average Waiting Time

```text
AVG([Waiting Days])
```

---

# 📈 Tableau Dashboard

The Tableau dashboard is designed for healthcare management and operational teams.

## Executive Dashboard

The executive dashboard provides:

* Total Appointments
* Attended Appointments
* No-Show Appointments
* No-Show Rate
* Attendance Rate
* Average Waiting Time
* SMS Reminder Coverage

### Recommended visualizations

* KPI cards
* Monthly appointment trend
* No-show trend
* No-show rate by age group
* No-show rate by gender
* No-show rate by neighbourhood
* SMS received vs. no-show
* Waiting-time analysis
* Health-condition analysis

---

# 🔎 Key Analytical Areas

## 1. Demographic Analysis

Analyze no-show behavior across:

* Age groups
* Gender
* Patient segments
* Geographic/neighbourhood segments

Example age buckets:

```text
<25
25–34
35–44
45–54
55–64
65+
```

---

## 2. Appointment Behavior

Analyze the relationship between:

* Scheduled date
* Appointment date
* Waiting period
* Day of week
* Month
* Appointment frequency

A key metric is:

```text
Waiting Days =
Appointment Date - Scheduled Date
```

This helps determine whether longer waiting periods are associated with higher no-show rates.

---

## 3. SMS Reminder Analysis

One of the important business questions is:

> **Does receiving an SMS reminder influence appointment attendance?**

The dashboard compares:

```text
SMS Received
       vs.
No-Show Rate
```

This can help healthcare management evaluate the effectiveness of reminder programs.

---

## 4. Health Condition Analysis

No-show behavior can also be analyzed against patient health characteristics such as:

* Hypertension
* Diabetes
* Alcoholism
* Handicap/disability category

The purpose is not to make clinical conclusions but to identify **operational patterns within the appointment population**.

---

# 🔐 Data Privacy & Healthcare Considerations

Because this is a healthcare analytics project, the solution follows privacy-conscious analytical practices.

The project focuses on **aggregated operational analysis** rather than exposing personally identifiable patient information.

Key principles include:

* Avoid unnecessary patient-level exposure
* Use anonymized identifiers
* Apply appropriate access controls
* Restrict sensitive data access
* Use aggregated reporting where possible
* Implement Row-Level Security where required

---

# 🔒 Row-Level Security

For an enterprise Tableau implementation, Row-Level Security can be implemented so that users only see data relevant to their assigned organization, region, or clinic.

Example:

```text
User
 ↓
User-to-Region Mapping
 ↓
Region Filter
 ↓
Tableau Dashboard
```

For example:

```text
Regional Manager → Region A
Clinic Manager   → Clinic B
Executive        → All Regions
```

This approach prevents unauthorized access to data outside a user's responsibility.

---

# ⚡ Tableau Performance Optimization

Performance optimization is considered as part of the project design.

Potential optimization techniques include:

* Extract instead of live connection where appropriate
* Tableau Hyper extracts
* Reduce unnecessary columns
* Optimize SQL queries
* Create aggregated tables
* Minimize complex calculations
* Reduce unnecessary dashboard objects
* Use efficient filters
* Avoid excessive quick filters
* Optimize relationships and joins
* Use Performance Recording to identify bottlenecks

---

# 🛠️ Technology Stack

| Technology                 | Purpose                                    |
| -------------------------- | ------------------------------------------ |
| **MySQL**                  | Data storage, cleaning & transformation    |
| **SQL**                    | Data preparation & analytical queries      |
| **Tableau Desktop**        | Data visualization & dashboard development |
| **Tableau Server / Cloud** | Dashboard publishing & governance          |
| **Tableau Prep**           | Data preparation where applicable          |
| **GitHub**                 | Version control & project documentation    |

---

# 📁 Project Structure

```text
Medical-Appointment-No-Shows/
│
├── README.md
│
├── data/
│   ├── raw/
│   └── processed/
│
├── sql/
│   ├── 01_create_database.sql
│   ├── 02_data_cleaning.sql
│   ├── 03_deduplication.sql
│   ├── 04_data_validation.sql
│   └── 05_business_queries.sql
│
├── tableau/
│   ├── Medical_Appointment_No_Shows.twbx
│   └── dashboards/
│
├── images/
│   ├── executive_dashboard.png
│   ├── no_show_analysis.png
│   └── patient_analysis.png
│
└── documentation/
    ├── requirements.md
    ├── data_dictionary.md
    ├── data_model.md
    └── business_requirements.md
```

---

# 📋 Business Requirements

### BR-01 – Appointment Overview

The dashboard should display total appointment volume and attendance performance.

### BR-02 – No-Show Analysis

Users should be able to analyze no-show rates across different dimensions.

### BR-03 – Demographic Analysis

Users should be able to analyze no-shows by age and gender.

### BR-04 – Geographic Analysis

Users should be able to analyze performance by neighbourhood/clinic.

### BR-05 – SMS Effectiveness

Users should be able to compare attendance between patients who received SMS reminders and those who did not.

### BR-06 – Waiting Time

Users should be able to analyze the relationship between appointment waiting time and no-show behavior.

### BR-07 – Healthcare Factors

Users should be able to analyze appointment behavior across selected health-related attributes.

### BR-08 – Security

Users should only have access to the data permitted by their role.

---

# 👥 Target Users

The dashboard is designed for:

* Healthcare Executives
* Hospital Operations Managers
* Clinic Managers
* Appointment Scheduling Teams
* Healthcare Analysts
* BI Developers
* Data Analysts

---

# 💡 Expected Business Value

The solution can help healthcare organizations:

* Identify high-risk appointment segments
* Improve appointment utilization
* Optimize reminder strategies
* Reduce unused appointment slots
* Improve scheduling decisions
* Identify operational bottlenecks
* Support data-driven resource planning
* Improve patient access to healthcare

---

# 🚀 Future Enhancements

Potential enhancements include:

* Predictive no-show modeling
* Machine learning risk scoring
* Automated appointment reminders
* Patient segmentation
* Clinic-level benchmarking
* Forecasting appointment demand
* Tableau Pulse / automated insights
* Automated data refresh
* Advanced Row-Level Security
* Tableau Server/Cloud governance
* Executive subscription and alerting

---

# 📊 Project Outcome

This project demonstrates an end-to-end **healthcare BI and analytics workflow**:

```text
Business Requirement
        ↓
Data Understanding
        ↓
Data Cleaning
        ↓
Data Modeling
        ↓
SQL Development
        ↓
Tableau Data Connection
        ↓
Calculated Fields
        ↓
Dashboard Development
        ↓
Performance Optimization
        ↓
Security
        ↓
Publishing & Governance
        ↓
Business Insights
```

The ultimate goal is to convert healthcare appointment data into **actionable operational intelligence that can help reduce appointment no-shows and improve healthcare resource utilization.**

---

## 👨‍💻 Author

**Pradeep Kumar**

Healthcare Analytics | Tableau | SQL | Business Intelligence

---

## ⭐ Skills Demonstrated

`SQL` `MySQL` `Tableau` `Tableau Desktop` `Tableau Cloud` `Data Modeling` `Data Cleaning` `Healthcare Analytics` `Dashboard Design` `LOD Expressions` `Table Calculations` `Performance Optimization` `Row-Level Security` `BI Consulting`

