# Garment Factory Cost Analysis

A Power BI dashboard designed to explore garment-manufacturing cost, revenue, production, machine utilization, manpower, profitability and operational performance using a daily operational dataset.

## Project Overview

This project presents a manufacturing performance dashboard for examining cost composition, production performance, profit/loss, target achievement and the relationship between machine count and productivity. The dashboard combines summary KPIs with time-based and operational visuals to provide an overview of performance across 2023.

The portfolio case study uses anonymized or illustrative presentation material where applicable. It does not identify the original company.

## Dashboard Highlights

- **Total Cost:** 169.03M
- **Total Revenue:** -37.88M (as displayed in the dashboard KPI)
- **Total Production:** 3M
- **Total Machines:** 75K
- **Total Manpower:** 211K

The dashboard includes:

- Cost by date
- Profit/Loss by date
- Sector-wise cost breakdown
- Remarks distribution (Profit, Loss and Holiday)
- Percentage achieved by date
- Machine count and machine productivity relationship
- Date-range filtering

## Analysis Areas

### Cost and Profitability
The dashboard tracks cost over time and presents profit/loss trends to support review of financial performance across the reporting period.

### Sector-wise Cost
Cost is broken down into visible categories including Salary, Overtime, Tiffin, Night and Other Expenses, with overhead-related cost also represented in the source data.

### Production and Target Achievement
The percentage-achieved chart compares production achievement across the year, while the dashboard's KPI cards provide aggregate production figures.

### Machine Productivity
A scatter plot explores the relationship between the number of machines and machine productivity.

### Operational Remarks
The dashboard summarizes records classified as Profit, Loss or Holiday.

## Data and Model

The project uses a daily operational dataset containing fields visible in the workbook and Power BI model, including:

- Date
- Manpower and Salary
- Overtime, Tiffin, Night and Other Expenses
- H/O overhead cost and Total Cost Amount
- Number of Lines and Machines
- Man-Machine Ratio
- Target and Production
- Income on CM Wise
- Profit/Loss and Remarks

The screenshots below document the source-data structure and the Power BI data/model views available in the project.

## Screenshots

### Power BI Data Model

![Power BI data model](screenshots/garment-cost-data-model.png)

### Data Fields — 1

![Power BI fields screenshot 1](screenshots/garment-cost-fields-1.png)

### Data Fields — 2

![Power BI fields screenshot 2](screenshots/garment-cost-fields-2.png)

### Data Fields — 3

![Power BI fields screenshot 3](screenshots/garment-cost-fields-3.png)

### Power BI Data View

![Power BI report data view](screenshots/garment-cost-report-view.png)

### Excel Source Data

![Excel source data](screenshots/garment-cost-source-data.png)

## Repository Structure

```text
Garment_Factory_Cost_Analysis/
├── dashboard/
│   └── BEQ Knit Cost Summary of 2023 Dashboard.pbix
├── documentation/
│   └── Garment_Factory_Cost_Analysis_Case_Study.pdf
├── screenshots/
│   ├── garment-cost-data-model.png
│   ├── garment-cost-fields-1.png
│   ├── garment-cost-fields-2.png
│   ├── garment-cost-fields-3.png
│   ├── garment-cost-report-view.png
│   └── garment-cost-source-data.png
└── README.md
```

## Repository Contents

- **Power BI dashboard:** `dashboard/`
- **Case study PDF:** `documentation/`
- **Supporting screenshots:** `screenshots/`

## Case Study

The accompanying PDF documents the dashboard, its data structure, visualizations, interpretation and analysis.

[Open the case study PDF](documentation/Garment_Factory_Cost_Analysis_Case_Study.pdf)

## Confidentiality Note

This repository is intended as a portfolio demonstration. Company-identifying information has been omitted from the project presentation. Any material shared publicly should be reviewed to ensure that it does not contain confidential, proprietary or personally identifiable information.

## Author

**Kazi Mahfujur Rahman**
