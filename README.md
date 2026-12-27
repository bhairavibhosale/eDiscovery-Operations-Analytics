# eDiscovery Operations Dashboard| SQL & Power BI

## Project Overview

This project focuses on analysing eDiscovery operations data using MySQL and Microsoft Power BI to evaluate document processing performance, monitor workload distribution, and assess service-level agreement (SLA) compliance.

The project uses SQL to extract, transform, and analyse operational data, followed by an interactive Power BI dashboard to present key performance indicators and business insights.

The dashboard provides an overview of operational performance, document processing efficiency, team productivity, and delivery performance, helping management identify bottlenecks and monitor operational effectiveness.

## Business Objectives

- Monitor document volumes received and processed.
- Evaluate overall document processing efficiency.
- Track work request volumes and processing status.
- Analyse workload distribution across operational teams.
- Monitor SLA compliance and overdue requests.
- Evaluate turnaround time (TAT) and delivery performance.
- Identify operational bottlenecks and areas requiring improvement.

## Dataset Description

The project uses a relational database named `EDISCOVERYANALYTICS`, consisting of three tables.

| Table | Description |
|---|---|
| Clients | Contains client information, including client name, industry, and region. |
| Projects | Contains project details, including project type, start date, end date, and project status. |
| WorkRequests | Contains work request details, including request type, received date, due date, actual delivery date, document volumes, priority, assigned team, and overall status. |

## Tools & Technologies

- **MySQL** – Database management and SQL analysis.
- **Microsoft Power BI Desktop** – Interactive dashboard development.
- **DAX** – KPI calculations and business metrics.
- **Power Query** – Data transformation and preparation.
- **Data Modelling** – Establishing relationships between relational datasets.

## SQL Analysis

SQL was used to extract and analyse operational data and calculate key performance metrics.

### SQL Concepts Used

- SELECT statements and filtering
- INNER JOIN and LEFT JOIN
- Aggregate functions
- GROUP BY and HAVING
- Common Table Expressions (CTEs)
- Subqueries
- Window Functions
- CASE statements
- Date calculations

### Key Analysis Performed

- Total documents received and processed.
- Remaining document volume.
- Document processing percentage.
- Work request distribution by status.
- Team-wise document processing performance.
- Client-wise document processing analysis.
- Ranking clients based on document volumes processed.
- Work request turnaround time analysis.
- SLA compliance and overdue request analysis.

## Power BI Dashboard

The Power BI report consists of two interactive pages.

### 1. Operations Overview

Provides a consolidated view of operational performance and document processing activities.

![Operations Overview](images/Screenshot%202026-12-27%20175724.png)

**Key Performance Indicators:**
- Total Work Requests
- Overdue Work Requests
- Overdue Request Percentage
- Average Turnaround Time
- Document Processing Percentage

**Visualizations:**
- Monthly Work Request Volume
- Work Request Status Distribution
- Work Requests by Assigned Team
- Request Type Distribution
- Documents Received vs. Processed by Team
- Team-wise Processing Performance

### 2. SLA & Team Performance

Focuses on delivery performance, turnaround time, and workload distribution across operational teams.
![Client and Project Analysis](images/Screenshot%202026-12-27%20182236.png)
**Visualizations:**
- Delivery Performance Breakdown
- Team-wise Overdue Percentage
- Average Turnaround Time by Team
- Work Request Delivery Status
- Team-level SLA Performance

## Key Business Metrics

The analysis produced the following operational insights:

| Metric | Result |
|---|---:|
| Total Documents Received | 673,000 |
| Total Documents Processed | 519,800 |
| Remaining Documents | 153,200 |
| Document Processing Percentage | 77.24% |
| Completed Work Requests | 13 |
| On-Time Deliveries | 8 |
| On-Time Delivery Percentage (Completed Requests) | 61.54% |
| Overdue Work Requests | 17 |
| Overdue Request Percentage | 56.67% |

## DAX Implementation

DAX measures were developed to calculate operational KPIs and support interactive dashboard analysis.

Key calculations include:

- Total Work Requests
- Total Documents Received
- Total Documents Processed
- Document Processing Percentage
- Remaining Document Volume
- Overdue Work Requests
- Overdue Request Percentage
- Average Turnaround Time
- Team-wise SLA Performance
- Delivery Status Classification

## Key Learnings

- Designing relational databases for operational analytics.
- Writing SQL queries using joins, CTEs, subqueries, and window functions.
- Performing data aggregation and ranking using SQL.
- Calculating operational KPIs and turnaround time.
- Building interactive Power BI dashboards.
- Developing DAX measures for business performance monitoring.
- Analysing workload distribution and SLA compliance.
- Translating operational data into meaningful business insights.

## Project Outcome

Developed an end-to-end analytics solution using MySQL and Power BI to evaluate eDiscovery operations, monitor document processing efficiency, analyse team performance, and track SLA compliance.

The project demonstrates the application of SQL for data analysis and Power BI for interactive reporting and operational performance monitoring.
