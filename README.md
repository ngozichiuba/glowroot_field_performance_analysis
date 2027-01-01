# GlowRoot Naturals Field Activation Performance Report (6 April – 16 May 2026)

![GlowRoot_ Natural_Header](image.png)

## Executive Summary
Promoters logged 1,506 task entries across 15 outlets and 10 Lagos areas, covering 6,498 tasks. Tasks took 26.37 minutes on average and scored 76.94% on quality. 75.0% of logs are Completed, 14.5% Overdue and 10.4% Pending.

Three issues stand out. Samples Distributed makes up 72% of all tasks. Three promoters (Ngozi Iwu, Segun Ogundipe and Peter Osagie) take about 33 minutes per log, against a team average of 26.37. Ikorodu, Ajah and Alaba have the largest share of Overdue and Pending work. Coaching the slowest promoters, rebalancing coverage and clearing the backlog would lift completion and quality.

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
The data table, the PivotTables and the dashboard are all in that one project workbook linked under References.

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

Samples Distributed is the largest task type at every outlet, from 58.6% of tasks at Shoprite Ikeja to 77.7% at Addide Supermarket Yaba. Sales Conversion is strongest at Ebeano Supermarket Lekki (93 tasks), Grand Square Ikeja (92) and Justrite Yaba (85). Compliance Check and Product Demo stay low everywhere, with no outlet above 26 compliance checks or 42 product demos (both at Grand Square Ikeja).

#### Table 4: Performance by Task Type

| Task type | Logs | Tasks | Avg time (mins) | Avg quality |
|:---|---:|---:|---:|---:|
| Samples Distributed | 301 | 4,681 | 19.2 | 76.7% |
| Sales Conversion | 209 | 821 | 29.4 | 76.7% |
| Outlet Visit | 434 | 434 | 24.8 | 77.0% |
| Product Demo | 353 | 353 | 39.7 | 77.0% |
| Compliance Check | 209 | 209 | 14.4 | 77.2% |

Completion time varies far more by task type than quality does. Product Demo is the slowest at 39.7 minutes per log, nearly three times as long as a Compliance Check (14.4 minutes). Samples Distributed drives volume with 4,681 tasks (about 16 per log) at 19.2 minutes per log. Quality is almost identical across all types, from 76.7% to 77.2%.


### Performance by Outlet

#### Table 5: Performance by Outlet 
| Outlet | Logs | Tasks | Avg time (mins) | Avg quality | Logs not completed |
|:---|---:|---:|---:|---:|---:|
| Justrite Yaba | 121 | 671 | 25.7 | 76.2% | 29 |
| Ebeano Supermarket Lekki | 128 | 665 | 26.1 | 76.0% | 34 |
| Grand Square Ikeja | 161 | 592 | 26.2 | 78.3% | 39 |
| SPAR Ikorodu | 124 | 536 | 29.6 | 73.1% | 41 |
| Addide Supermarket Yaba | 110 | 493 | 21.8 | 80.7% | 17 |
| Justrite Surulere | 105 | 483 | 26.3 | 79.2% | 24 |
| Roban Stores Festac | 104 | 431 | 27.6 | 76.0% | 28 |
| Marina Mall Waterfront | 94 | 418 | 27.0 | 77.7% | 21 |
| Ebeano Supermarket Ajah | 111 | 412 | 27.9 | 77.0% | 34 |
| Shoprite Lekki | 107 | 411 | 26.5 | 76.4% | 24 |
| Genesis Supermarket Surulere | 107 | 399 | 25.8 | 78.9% | 23 |
| SPAR Ajah | 73 | 326 | 28.7 | 72.0% | 21 |
| Everyday Market Alaba | 70 | 303 | 25.2 | 77.5% | 20 |
| City Mall Onikan | 53 | 242 | 24.7 | 77.2% | 14 |
| Shoprite Ikeja | 38 | 116 | 24.7 | 76.6% | 7 |
| **Total** | **1,506** | **6,498** | **26.37** | **76.94%** | **376** |

Addide Supermarket Yaba is the best-balanced outlet. It has the fastest average time (21.8 minutes), the highest quality (80.7%) and one of the lowest rates of logs not completed (17 of 110, or 15.5%), while still ranking fifth on tasks.

SPAR Ikorodu is the main concern. It has the slowest average time (29.6 minutes), low quality (73.1%) and the most logs not completed (41 of 124, or 33.1%), even though it ranks fourth on volume. SPAR Ajah has the lowest quality (72.0%) and the second-slowest time (28.7 minutes). Ebeano Supermarket Ajah also has a high share not completed (34 of 111, or 30.6%).

Grand Square Ikeja logged the most entries (161) but ranks third on tasks. Shoprite Ikeja has the fewest logs (38) and tasks (116), though its quality (76.6%) is close to the team average.


### Promoter Efficiency

#### Table 6: Average completion time by promoter
| Promoter | Logs | Tasks | Avg time (mins) | Avg quality | Logs not completed |
|:---|---:|---:|---:|---:|---:|
| Fatima Sule | 92 | 498 | 21.4 | 83.9% | 13 |
| Chuka Obi | 84 | 267 | 23.6 | 84.5% | 7 |
| Kelvin Eze | 51 | 208 | 23.9 | 86.4% | 8 |
| Bashir Yakubu | 76 | 286 | 24.6 | 77.5% | 21 |
| Emeka Nwosu | 92 | 299 | 24.8 | 77.5% | 21 |
| Funmilayo Adebayo | 72 | 397 | 24.8 | 75.8% | 14 |
| Yusuf Aliyu | 84 | 364 | 25.4 | 75.5% | 22 |
| Grace Effiong | 83 | 400 | 25.5 | 77.0% | 20 |
| Amaka Eze | 85 | 367 | 25.5 | 78.9% | 26 |
| Blessing Adeyemi | 83 | 410 | 25.9 | 77.3% | 14 |
| Halima Bello | 77 | 229 | 26.0 | 77.7% | 22 |
| Tunde Bakare | 71 | 341 | 26.1 | 76.6% | 15 |
| Aisha Mohammed | 87 | 356 | 26.2 | 77.5% | 24 |
| Chidinma Okafor | 71 | 305 | 26.3 | 78.0% | 11 |
| Ifeoma Chukwu | 87 | 346 | 27.3 | 76.6% | 20 |
| David Okonkwo | 57 | 187 | 28.1 | 78.9% | 12 |
| Temitope Owolabi | 73 | 352 | 28.2 | 76.8% | 22 |
| Peter Osagie | 65 | 332 | 33.0 | 65.7% | 33 |
| Segun Ogundipe | 62 | 359 | 33.1 | 65.3% | 29 |
| Ngozi Iwu | 54 | 195 | 33.3 | 65.2% | 22 |

**Fatima Sule** is the most efficient promoter. She is the fastest (21.4 mins), has strong quality (83.9%) and the highest task count (498). Kelvin Eze (86.4%) and Chuka Obi (84.5%) post the best quality. Peter Osagie, Segun Ogundipe and Ngozi Iwu are the weakest. They take about 33 minutes per log, score about 65% on quality, and leave 41% to 51% of their logs not completed.

Most promoters perform within a narrow range, so the main gap is these three. Coaching them, or pairing them with Fatima Sule, would lift the team aaverage most.

### Area Performance 

#### Table 7: Performance by Area

| Area | Logs | Tasks | Avg time (mins) | Avg quality | Logs not completed |
|:---|---:|---:|---:|---:|---:|
| Yaba | 231 | 1,164 | 23.8 | 78.4% | 46 |
| Lekki | 235 | 1,076 | 26.3 | 76.2% | 58 |
| Surulere | 212 | 882 | 26.0 | 79.0% | 47 |
| Ajah | 184 | 738 | 28.2 | 75.0% | 55 |
| Ikeja | 199 | 708 | 26.0 | 78.0% | 46 |
| Ikorodu | 124 | 536 | 29.6 | 73.1% | 41 |
| Festac | 104 | 431 | 27.6 | 76.0% | 28 |
| Marina | 94 | 418 | 27.0 | 77.7% | 21 |
| Alaba | 70 | 303 | 25.2 | 77.5% | 20 |
| Onikan | 53 | 242 | 24.7 | 77.2% | 14 |
| **Total** | **1,506** | **6,498** | **26.37** | **76.94%** | **376** |

Yaba leads on volume (1,164 tasks) and is also the fastest area (23.8 mins). Surulere has the highest quality (79.0%). Ikorodu is the weakest area, with the slowest time (29.6 mins), the lowest quality (73.1%) and 33.1% of its logs not completed. Ajah is also below average on all three measures.

Yaba and Surulere are the strongest areas. Ikorodu and Ajah need the most support.

## Recommendations

1. **Coach the three weakest promoters.** Peter Osagie, Segun Ogundipe and Ngozi Iwu average about 33 minutes per log, score about 65% on quality, and leave 41% to 51% of their logs not completed. Pair them with Fatima Sule (21.4 mins, 83.9% quality) and review their logs weekly.
2. **Fix the SPAR Ikorodu and SPAR Ajah outlets.** SPAR Ikorodu has the slowest average time (29.6 mins) and 33.1% of its logs not completed. SPAR Ajah has the lowest quality (72.0%). Review how tasks are done at these outlets and ask the outlet managers for support.
3. **Focus support on Ikorodu and Ajah.** These are the weakest areas, with quality of 73.1% and 75.0% and 33.1% and 29.9% of logs not completed. Assign an extra supervisor or more frequent check-ins.
4. **Cut the overdue and pending backlog.** 376 logs (25%) were not completed: 219 Overdue and 157 Pending. Set a same-day close-out rule for open logs, with a weekly list of overdue items.
5. **Copy what works at Addide Supermarket Yaba.** It is the fastest outlet (21.8 mins) with the best quality (80.7%) and a low share of logs not completed. Share its routine with other outlets.
6. **Shorten Product Demos.** Product Demo averages 39.7 minutes per log, nearly three times a Compliance Check (14.4 mins). A demo script or checklist would save time.
7. **Widen the range of tasks.** Samples Distributed makes up 72.0% of all tasks, and Compliance Check only 3.2%. Set targets for demos and compliance checks so field work is more balanced.
8. **Build up low-activity outlets.** Shoprite Ikeja (116 tasks) and City Mall Onikan (242) get far less activity than Justrite Yaba (671). Add more visits there, or review whether they are worth the effort.

## Tools Used

- **Microsoft Excel** for data storage, cleaning and analysis
- **Excel Tables** to structure the 1,506 task logs in `GlowRoot Field Data`
- **PivotTables** to summarise tasks, completion time, quality and status by outlet, task type, promoter and area
- **Excel Dashboard** to present the headline KPIs and charts in one view

## Conclusion

GlowRoot Naturals logged 6,498 completed tasks across 1,506 field logs, with an average completion time of 26.37 minutes and average quality of 76.94%. One in four logs (376, or 25%) was not completed, made up of 219 Overdue and 157 Pending. The problems are concentrated: three promoters (Peter Osagie, Segun Ogundipe and Ngozi Iwu) average about 65% quality, the Ikorodu and Ajah areas trail the rest, and Samples Distributed makes up 72% of all activity. Coaching the weakest promoters, supporting SPAR Ikorodu and SPAR Ajah, clearing the overdue and pending backlog, and copying what works at Addide Supermarket Yaba would raise quality and completion rates across the field team.

## References

- **Project workbook:** [glowroot-naturals-excel-dashboard.xlsx](glowroot_naturals_excel_dashboard.xlsx), which holds the data table, PivotTables and dashboard
