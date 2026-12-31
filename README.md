# GlowRoot Naturals Field Activation Performance Report (6 April – 16 May 2026)

![GlowRoot_ Natural_Header](image.png)

## Executive Summary
Promoters logged 1,506 task entries across 15 outlets and 10 Lagos areas, covering 6,498 tasks. Tasks took 26.37 minutes on average and scored 76.94% on quality. 75.0% of logs are Completed, 14.5% Overdue and 10.4% Pending.

Three issues stand out. Samples Distributed makes up 72% of all tasks. Three promoters (Ngozi Iwu, Segun Ogundipe and Peter Osagie) take about 33 minutes per task, against a team average of 26.37. Ikorodu, Ajah and Alaba have the largest share of Overdue and Pending work. Coaching the slowest promoters, rebalancing coverage and clearing the backlog would lift completion and quality.

## Business Context
GlowRoot Naturals is a skincare and haircare brand running an in-store promoter campaign across retail outlets in Lagos. Promoters log daily activity by task type, status and location. The Trade Marketing team needed a one-page view of where field effort is going, how efficiently promoters work and how much logged activity is actually getting completed.
As a junior data analyst, I turned the raw task log into an Excel dashboard for a Monday review call. This is a course capstone project, and the brand and data are fictional.

## Objectives
- What are the headline task volume, average completion time and average quality score?
- Which outlets generate the most task activity, and in which task types?
- Which promoters take the longest to complete tasks?
- What proportion of tasks are Completed, Overdue or Pending?

## Data Overview
The data is the GlowRoot Naturals field activity log, supplied as an Excel workbook. It covers 6 April to 16 May 2026 and contains 1,506 rows (one per task log) across 9 columns: Date, Promoter Name, Area, Outlet Name, Task Type, Tasks Completed, Completion Time (mins), Quality Score (%) and Status. It spans 20 promoters, 15 outlets, 10 areas, 5 task types and 3 statuses.

## Dashboard 
![GlowRoot_ Natural_ Performance_ Dashboard](GlowRoot_Naturals_Field_Activation_Performance_Dashboard.png)
Figure 1: GlowRoot Naturals Field Activation Performance Dashboard

The Area slicer filters every KPI and chart on the dashboard.

## Key Findings
- 6,498 tasks were logged, with a 26.37 min average completion time and a 76.94% average quality score.
- 75.0% of logs are Completed, 14.5% Overdue and 10.4% Pending.
- Samples Distributed accounts for 4,681 tasks (72%). Product Demo is the slowest task type at 39.7 min.
- Justrite Yaba (671) and Ebeano Supermarket Lekki (665) are the busiest outlets. Shoprite Ikeja (116) is the least active.
- SPAR Ikorodu has the highest share of incomplete logs (33.1%) and, with SPAR Ajah, the lowest quality (73.1% and 72.0%).
- Ngozi Iwu, Segun Ogundipe and Peter Osagie are slowest (about 33 min). Fatima Sule is fastest at 21.39 min.
- Ikorodu has the weakest area results: 29.57 min average and 73.1% quality.

## Data Cleaning and Transformation
All steps were done in Excel.
- Converted the raw range into a formatted Excel Table.
- Checked for blank rows and duplicate entries: none found among the 1,506 logs.
- Confirmed Date is stored as a date type.
- Checked Promoter Name, Area, Outlet Name, Task Type and Status for inconsistent capitalisation and spacing: none found.
- Built the PivotTables and an Area slicer connected to all of them.

## Detailed Findings & Analysis
### Headline Performance
Table 1: Headline KPIs
|Metric | Value
|:---|---:|
|Total Tasks Completed |6,498|
|Average Completion Time |26.37 mins|
|Average Quality Score| 76.94%|

The 6,498 figure sums the Tasks Completed column across all 1,506 logs. The status table counts log entries (rows), so the two measures differ.

### Work Completion Health
Table 2: Task completion health by status
| Status| Logs| Share of logs | Tasks| Avg time (mins)| Avg quality|
|:--- |---:| ---:| ---:|---:| ---:|
|Completed|1,130 |75.0%|4,715 |25.6|77.3%|
|Overdue |219 |14.5% |1,226 |28.6 |76.0%|
|Pending |157 |10.4% |557 |28.7 |75.4%|
|Total |1,506 |100% |6,498|

Overdue and Pending logs take about three minutes longer than Completed ones.

### Activity Concentration
#### Table 3: Tasks by outlet and task type
| Outlet| Compliance Check| Outlet Visit | Product Demo| Sales Conversion| Samples Distributed| Total
|:--- |---:| ---:| ---:|---:| ---:|---:|
|Justrite Yaba| 15| 28 |24| 85| 519| 671|
|Ebeano Supermarket Lekki|15|37|25|93|495| 665|
|Grand Square Ikeja| 26| 46| 42| 92| 386 |592|
|SPAR Ikorodu|15| 33| 35| 59| 394| 536|
|Addide Supermarket Yaba| 21|33| 24| 32| 383| 493|
|Justrite Surulere|  16| 21| 26| 68| 352| 483|
| Roban Stores Festac| 10| 32 |21| 47| 321| 431|
| Marina Mall Waterfront| 10| 28| 24|70 |286| 418|
|Ebeano Supermarket Ajah| 15| 36| 32| 46| 283| 412|
| Shoprite Lekki| 21| 29| 27| 38| 296|411|
|Genesis Supermarket Surulere|14| 36|29| 31| 289| 399|
|SPAR Ajah| 6| 23| 18| 53| 226| 326|
|Everyday Market Alaba|11| 20| 12| 57| 203| 303|
|City Mall Onikan| 9| 16| 7| 30| 180| 242|
|Shoprite Ikeja| 5| 16| 7| 20| 68| 116|
| Grand Total| 209| 434| 353| 821| 4,681| 6,498|
















