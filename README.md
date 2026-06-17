# Power BI Clinic Intake Analytics Dashboard

Interactive Power BI healthcare operations dashboard built with a synthetic clinic intake dataset, AWS S3-hosted CSV source, KPI reporting, and business intelligence portfolio documentation.

## Project Overview

This project demonstrates a healthcare operations analytics dashboard designed to help clinic leaders understand patient intake activity, intake-channel performance, processing efficiency, staff time savings, patient wait time, and estimated revenue opportunity.

The dashboard was developed as a portfolio project for Elevate AI Solutions to show how raw operational data can be transformed into executive-level business intelligence using Power BI.

## Business Problem

Many healthcare clinics still rely on fragmented intake workflows, paper forms, manual front-desk processing, and limited visibility into patient flow. These issues can contribute to:

* Longer patient wait times
* Delayed intake completion
* Increased front-office administrative burden
* Missed revenue opportunities
* Limited visibility into intake-channel performance
* Difficulty identifying operational bottlenecks

This dashboard models how clinic intake data can be converted into actionable KPIs for operational decision-making.

## Project Goals

The goals of this project were to:

* Build an interactive Power BI dashboard from structured clinic intake data
* Track patient intake volume over time
* Compare intake activity by channel
* Monitor completion rate, processing time, wait time, staff time savings, and estimated revenue opportunity
* Demonstrate cross-filtering and interactive BI behavior
* Create a professional portfolio artifact for healthcare analytics, data engineering, and BI reporting roles

## Tools & Technologies

* Power BI
* Power BI Semantic Model
* DAX measure concepts
* AWS S3
* CSV dataset
* Healthcare operations analytics
* KPI dashboard design
* Business intelligence reporting
* Data visualization
* Synthetic data generation

## Repository Contents

| File                                               | Description                                            |
| -------------------------------------------------- | ------------------------------------------------------ |
| `ai-driven-clinic-intake-analytics-dashboard.pbix` | Power BI dashboard file                                |
| `clinic_intake_synthetic.csv`                      | Synthetic clinic intake dataset used for the dashboard |
| `clinic-intake-dashboard.png`                      | Screenshot of the Power BI dashboard                   |
| `README.md`                                        | Project documentation                                  |

## Dataset Description

The dataset is synthetic and was created for portfolio demonstration purposes. It does not contain real patient information, protected health information, or personally identifiable healthcare data.

Example fields include:

* `intake_id`
* `intake_date`
* `month`
* `clinic_name`
* `city`
* `state`
* `department`
* `intake_channel`
* `visit_type`
* `patient_type`
* `insurance_type`
* `age_group`
* `intake_completed`
* `processing_time_minutes`
* `patient_wait_time_minutes`
* `patient_satisfaction_score`
* `estimated_revenue_opportunity`
* `staff_minutes_saved`
* `risk_band`

## Dashboard Features

The Power BI dashboard includes:

* Total intake volume KPI
* Intake completion rate KPI
* Average processing time KPI
* Average patient wait time KPI
* Estimated revenue opportunity KPI
* Staff time saved KPI
* Monthly intake volume trend by intake channel
* Interactive cross-filtering between visuals
* Branded executive-style dashboard layout
* Healthcare operations use case framing

## Key Performance Indicators

The dashboard focuses on the following operational KPIs:

### Total Intakes

Measures the number of intake records in the dataset.

### Completion Rate

Tracks the percentage of completed intake records.

### Average Processing Time

Shows the average number of minutes required to process intake activity.

### Average Patient Wait Time

Shows the average patient wait time in minutes.

### Estimated Revenue Opportunity

Summarizes estimated revenue opportunity associated with intake activity.

### Staff Time Saved

Models time savings associated with improved intake workflows.

## Interactivity

The dashboard demonstrates Power BI cross-filtering. When a user clicks a line, point, month, or intake channel, the KPI cards update to reflect the selected subset of data.

This allows users to explore questions such as:

* Which intake channel produced the most activity?
* How did intake volume change month over month?
* Which selected time period had the highest revenue opportunity?
* How do wait time and processing time change when a specific channel is selected?
* How can intake analytics support operational decision-making?

## Screenshot

![Power BI Clinic Intake Analytics Dashboard](clinic-intake-dashboard.png)

## How to Open the PBIX File

To view or modify the dashboard:

1. Download `ai-driven-clinic-intake-analytics-dashboard.pbix`.
2. Open the file in Power BI Desktop.
3. Review the report page, visuals, fields, and dataset structure.
4. Refresh or reconnect the CSV source if needed.

Power BI Desktop may require local file path adjustments depending on where the CSV is stored after download.

## Portfolio Context

This project was developed as part of a data engineering, data science, and AI/ML solutions portfolio. It demonstrates the ability to move from an operational healthcare workflow problem to a structured analytics dataset, semantic model, dashboard design, and executive reporting artifact.

The project supports roles such as:

* Data Engineer
* Data Scientist
* Cloud Data Engineer
* Analytics Engineer
* BI Developer
* Data Analyst
* AI/ML Solutions Consultant
* Healthcare Analytics Consultant

## Skills Demonstrated

* BI dashboard design
* KPI development
* Healthcare operations analytics
* Synthetic dataset preparation
* Power BI report creation
* Power BI semantic model usage
* Cross-filtering and interactive reporting
* AWS S3 data hosting concept
* Business problem translation
* Executive analytics communication
* Portfolio documentation

## Data Disclaimer

This project uses synthetic data only. No real patient data, protected health information, or confidential clinic records are included.

## Author

**Shani Sambrano**
Freelance Data Engineer | Data Scientist | AI/ML Solutions Consultant
Elevate AI Solutions
Orange County, California

## Related Links

* Elevate AI Solutions: https://elevate-aisolutions.com
* GitHub Organization: https://github.com/MariniaGroup
