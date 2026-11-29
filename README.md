# Human-Body-Intelligence-Dashboard
An interactive healthcare analytics dashboard built with Microsoft Power BI, featuring patient analytics, organ-specific indicators, KPI cards, demographic insights, and an interactive human anatomy navigation concept
# 🧬 Human Body Intelligence Dashboard | Power BI

An interactive healthcare analytics and human anatomy visualization project built using **Microsoft Power BI**. This project aims to transform patient and organ-related synthetic data into an interactive, visual analytics experience.

Instead of relying on traditional static charts, this dashboard explores an interactive human anatomy navigation concept to make healthcare data exploration more engaging and understandable.

> 🚧 **Project Status: In Progress**
>
> This dashboard is actively under development. Interactive organ navigation and additional analytical features are being developed incrementally.

---

## 📌 Project Overview

The Human Body Intelligence Dashboard is a Power BI project designed to explore patient demographics, organ-related measurements, analytical indicators, and interactive data visualization.

The project combines healthcare-themed data analytics with a modern dashboard design, featuring a human anatomy visual, KPI cards, filters, and organ-specific analytical concepts.

The objective is to demonstrate how data visualization and interactive reporting can make complex datasets easier to explore.

---

## 🎯 Project Objectives

- Develop a modern and interactive Power BI dashboard.
- Explore patient demographics and organ-related measurements.
- Create dynamic KPI cards using DAX.
- Analyze data through interactive charts and slicers.
- Develop an interactive human anatomy navigation concept.
- Practice data cleaning, data modeling, DAX, and dashboard design.
- Build a portfolio project demonstrating practical Data Analyst skills.

---

## 📊 Dashboard Features

### KPI Cards
- Total Patients
- Organs Monitored
- Total Measurements
- Flagged Indicators

### Patient Analytics
- Patient age distribution
- Gender distribution
- Region-based analysis
- Patient type filtering

### Organ Analytics
- Heart
- Brain
- Lungs
- Liver
- Kidneys
- Digestive System

### Interactive Elements
- Region slicer
- Gender slicer
- Patient Type slicer
- Organ navigation concept
- Organ-specific analytical views (under development)

---

## 🖥️ Dashboard Preview

![Human Body Intelligence Dashboard](Screenshots/dashboard-overview.png)

> Replace the screenshot above with your actual dashboard screenshot after uploading it to the Screenshots folder.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations and analytical measures |
| Microsoft Excel | Dataset storage and data source |
| GitHub | Project documentation and portfolio |

---

## 📁 Dataset Description

This project uses a synthetic healthcare dataset created for educational and dashboard development purposes.

The dataset contains fictional patient information and organ-related measurements.

### Dataset Tables

| Table | Description |
|---|---|
| Patients | Patient IDs, age, gender, region, patient type and visit dates |
| OrganMeasurements | Organ names, measurement values, metric names, units and dates |
| OrganMaster | Organ-related metadata and reference notes |

### Dataset Structure

The dataset includes information such as:

- Patient ID
- Age
- Gender
- Region
- Patient Type
- Visit Date
- Organ
- Metric
- Measurement Value
- Unit
- Measurement Date

---

## 📈 Key DAX Measures

### Total Patients

```DAX
Total Patients =
DISTINCTCOUNT(Patients[PatientID])
```

### Total Measurements

```DAX
Total Measurements =
COUNTROWS(OrganMeasurements)
```

### Organs Monitored

```DAX
Organs Monitored =
DISTINCTCOUNT(OrganMeasurements[Organ])
```

### Flagged Indicators

An illustrative indicator-count measure is used to explore selected synthetic measurement bands.

The thresholds used in this educational project are not medical diagnostic criteria.

---

## 🧹 Data Preparation

Data preparation is performed using Power Query.

The preparation process includes:

- Reviewing column names
- Assigning appropriate data types
- Checking patient identifiers
- Reviewing measurement columns
- Preparing tables for the data model
- Establishing relationships between tables

---

## 🔗 Data Model

The project uses a relational data model connecting patient records with organ measurements.

**Patients[PatientID] → OrganMeasurements[PatientID]**

Relationship:

- One-to-many
- Patients on the one side
- OrganMeasurements on the many side

---

## 🎨 Dashboard Design

The dashboard uses a modern healthcare-inspired visual theme.

Design elements include:

- Dark navy background
- Cyan accent colors
- Organ navigation panel
- Human anatomy illustration
- KPI cards
- Analytical charts
- Interactive slicers

The design aims to create an organized, visually engaging and easy-to-explore analytics experience.

---

## 🚀 Planned Improvements

- Clickable organ hotspots on the human anatomy illustration.
- Organ-specific navigation and detail pages.
- Dynamic organ analytics.
- Additional analytical visuals.
- Improved dashboard interactions.
- Enhanced insights and tooltips.
- Final dashboard optimization and documentation.

---

## 📂 Repository Structure

```text
Human-Body-Intelligence-PowerBI/
├── Dashboard/
├── Dataset/
├── Screenshots/
├── Documentation/
├── Assets/
└── README.md
```

---

## ⚠️ Disclaimer

This project uses synthetic and fictional data for educational, portfolio, and visualization purposes only.

It does not contain real patient records and is not intended for clinical use, medical diagnosis, treatment decisions, or health-risk assessment.

The illustrative indicator bands used in this dashboard are not validated clinical thresholds.

---

## 👨‍💻 Author

**Data Analytics | Power BI | SQL | Excel**

This project is part of my ongoing journey in Data Analytics, Business Intelligence, and interactive dashboard development.

---

⭐ If you find this project interesting, feel free to explore the repository and follow its development.
