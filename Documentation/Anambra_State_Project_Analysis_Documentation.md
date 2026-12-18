# 📊 Anambra State Project Analysis

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Tool-Excel-217346?logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/Language-DAX-1f6f43)
![Power Query](https://img.shields.io/badge/Power%20Query-M%20Language-blue)
![Data Coverage](https://img.shields.io/badge/Data-2024%E2%80%932026-green)

An end-to-end data analysis project that turns the Anambra State Government's project register (2024–2026) into clean, reliable insight, delivered as an interactive Power BI dashboard.

**Prepared by:** Joy Onyinye
**Data source:** [Anambra State Solution Lens portal](https://solutionlens.anambrastate.gov.ng/insights)
**Tools:** Microsoft Excel, Microsoft Power BI (Power Query, DAX)

---

## 📑 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem](#2-business-problem)
3. [Project Objectives](#3-project-objectives)
4. [Project Scope](#4-project-scope)
5. [Dataset Overview](#5-dataset-overview)
6. [Data Source](#6-data-source)
7. [Data Preparation, Cleaning and Validation](#7-data-preparation-cleaning-and-validation)
8. [Analytical Methodology](#8-analytical-methodology)
9. [Key Performance Indicators](#9-key-performance-indicators)
10. [Analysis Performed](#10-analysis-performed)
11. [Dashboard Development](#11-dashboard-development)
12. [Key Findings and Insights](#12-key-findings-and-insights)
13. [Recommendations](#13-recommendations)
14. [Project Limitations](#14-project-limitations)
15. [Tools](#15-tools)
16. [Project Workflow](#16-project-workflow)
17. [Report Structure](#17-report-structure)
18. [Conclusion](#18-conclusion)
19. [Appendix A: Data Dictionary](#appendix-a-data-dictionary)

---

## 1. Project Overview

This project analyses the register of projects carried out by the Anambra State Government between **2024 and 2026**. The dataset holds **196 projects**, each identified by a unique project code, and records the project title, work type, sector, sub-sector, ownership, status, delivery schedule, local government area (LGA), location and responsible ministry, department or agency (MDA).

The data was sourced from the Anambra State data portal and loaded into an Excel workbook, where the original category labels were reorganised into three separate fields: `Work_Type`, `Sector` and `Sub_sector`. The cleaned sheet was then loaded into Power BI, prepared in Power Query, enriched with a `Year` field derived from the project code, and summarised with DAX measures.

The results are presented in a **three-page interactive Power BI report**: a title page and two dashboard pages. The analysis examines how the portfolio is distributed by sector, work type, ownership, year, status, LGA and responsible MDA.

## 2. Business Problem

The government delivers a large number of projects across many sectors and communities, but the project register on its own does not show the overall picture. Without a consolidated view, decision-makers cannot readily answer questions such as:

- How many projects have been carried out, and how many are completed, in progress or still in procurement?
- Which sectors and types of work receive the most attention, and which receive the least?
- Are projects spread fairly across the 21 LGAs, or concentrated in a few?
- How many of the projects started in each year have actually been completed?
- Which projects have a clearly responsible MDA, and which do not?

This project converts the raw project register into structured, reliable insight that supports planning, oversight and public reporting.

## 3. Project Objectives

- Prepare a clean, consistent dataset from the raw project register.
- Define and calculate the key performance indicators (KPIs) that describe the overall project portfolio.
- Compare project counts across sectors, sub-sectors, work types and ownership.
- Measure delivery progress by status, schedule and year.
- Examine the geographical spread of projects across LGAs.
- Review responsibility allocation across MDAs.
- Build an interactive dashboard that stakeholders can explore.
- Translate the findings into practical, evidence-based recommendations.

## 4. Project Scope

### ✅ In scope

- All 196 projects in the 2024–2026 register.
- All ten sectors, 25 sub-sectors, six work types and five ownership groups.
- Descriptive analysis by sector, sub-sector, work type, ownership, year, status, LGA and responsible MDA.
- Data cleaning and reclassification in Excel, and transformation, DAX measures and dashboard development in Power BI.

### ❌ Out of scope

- Project timeline analysis, since start, target-completion and completion dates were not loaded into the model.
- Quality, impact or value-for-money assessment of any project.
- Forecasting or any comparison with periods before 2024.

## 5. Dataset Overview

| Attribute | Detail |
| --- | --- |
| Records | 196 projects (one row per project, unique project code) |
| Columns in original sheet | 17 |
| Columns in the final model table | 13 (11 loaded columns and 2 derived columns) |
| Period covered | Projects coded 2024, 2025 and 2026 |
| Sectors | 10 |
| Sub-sectors | 25 |
| Work types | 6 |
| Ownership groups | 5 |
| LGAs | 21 (every LGA in the state has at least one project) |
| Responsible MDAs | 1 named MDA, plus a "Not Allocatted" group (spelled this way in the model) |
| Status values | Completed, In progress, In procurement |

**Work_Type** *(what was done)*: New Construction, Rehabilitation / Reconstruction, Renovation / Upgrade, Programme / Service, Reclamation / Erosion Control, and Installation / Supply.

**Sector** *(area of public service)*: Roads and Transport, Health, Education and Skills, Drainage and Erosion, Water, Public Buildings and Utilities, Recreation and Environment, ICT and Governance, Markets and Commerce, and Agriculture.

**Sub_sector** *(type of asset or service)*: 25 values, such as Road, Primary Health Care, School Infrastructure and Water Scheme. Each belongs to one sector only.

**Ownership**: Public, health, educational, commercial and agricultural sector.

## 6. Data Source

The data is sourced from the Anambra State Solution Lens portal and held in an Excel workbook named **"Anambra state projects"**.

| Sheet | Purpose |
| --- | --- |
| `Projects 2024-2026` | Keeps the original data unchanged |
| `cleaned project 2024-2026` | Holds the cleaned and reclassified records; **this is the sheet Power BI loads through Power Query** |
| `Methodology`, `Data Dictionary`, `Row Rationale` | Record the classification rules and the reason for each project's values |

## 7. Data Preparation, Cleaning and Validation

### 7.1 Exploratory checks

- **Row and column count:** The original sheet contains 196 project rows and 14 columns.
- **Unique identifiers:** All 196 project codes are unique, so no duplicate projects exist.
- **Time coverage:** Project codes carry a year (for example, `PRJ-2024-000007`). The register contains projects coded 2024, 2025 and 2026.
- **Missing values:** The original sheet had blanks in Schedule, LGA, Location and Responsible MDA, among other columns. Their treatment is described in 7.2.

### 7.2 Cleaning steps

| Step | Action | Result |
| --- | --- | --- |
| 1 | Trimmed and standardised titles and labels in Excel (spacing, capitals, abbreviations and clear typos) | Consistent text |
| 2 | Assigned `Work_Type`, `Sector` and `Sub_sector` using documented rules | One value per field; 21 projects reclassified from what the source label implied |
| 3 | Filled blank Schedule values with "Not Yet Delivered" and the one blank LGA with "Ogbaru" | Every project has a schedule and an LGA |
| 4 | Dropped unused columns, including cost and date fields | Narrower table focused on classification and status |
| 5 | Promoted headers and set data types in Power Query | Correct field names and types |
| 6 | Removed Progress (%), the sheet's Year column and two empty columns | Only used fields remain |
| 7 | Replaced "Not Available" in Responsible MDA with "Not Allocatted" | Label for unassigned projects |
| 8 | Extracted the year from the project code to create `Full Date` and `Year` | Year available for trend analysis |

### 7.3 Calculated columns and measures

**Derived columns**

| Column | Logic | Purpose |
| --- | --- | --- |
| `Full Date` | The year segment of the project code, converted to a date (1 January of that year) | Supports the date hierarchy |
| `Year` | Year of the `Full Date` column | Projects per year |

**DAX measures**

| Measure | Definition |
| --- | --- |
| Number of Projects | `COUNTA` of `Code` |
| Number of projects completed | Count of rows where Status = "Completed" |
| Number of Projects in progress | Count of rows where Status = "In progress" |
| Number of projects in procurement | Count of rows where Status = "In procurement" |

### 7.4 Validation

- ✔️ 196 rows are loaded and every project code is unique.
- ✔️ The three status counts reconcile to the total: `78 + 117 + 1 = 196`.
- ✔️ The ten sector counts reconcile to the total: `66 + 35 + 26 + 17 + 16 + 16 + 7 + 7 + 5 + 1 = 196`.
- ✔️ The three year counts reconcile to the total: `145 + 9 + 42 = 196`.
- ✔️ The `Year` derived from the project code matches the year in the code for every row.
- ✔️ The six work type counts reconcile to the total: `122 + 23 + 21 + 16 + 8 + 6 = 196`.

## 8. Analytical Methodology

The analysis is descriptive and uses a consistent approach across every dimension:

1. **Aggregation:** Projects are counted by each dimension using the "Number of Projects" measure.
2. **Share of total:** Each segment is expressed as a percentage of the 196 projects to allow fair comparison.
3. **Ranking:** Segments are ranked to identify the largest and smallest.
4. **Completion rate:** Completed projects are divided by total projects within a sector, year or LGA.
5. **Cross-tabulation:** Sector, work type, year, status and LGA are compared against each other to find where progress differs.
6. **Cross-checking:** Every breakdown is reconciled back to the 196-project total.
7. **Visualization:** Results are charted and combined into an interactive Power BI report in which selecting any visual element filters the others.

## 9. Key Performance Indicators

| KPI | Value | Definition | On dashboard |
| --- | --- | --- | --- |
| Total Projects | 196 | Count of project codes | Yes |
| Projects Completed | 78 (39.8%) | Status = Completed | Yes |
| Projects In Progress | 117 (59.7%) | Status = In progress | Yes |
| Projects In Procurement | 1 (0.5%) | Status = In procurement | Yes |
| Projects with a named MDA | 42 (21.4%) | Ministry of Works and Infrastructure | Slicer only |
| Projects with no MDA | 154 (78.6%) | Responsible MDA = Not Allocatted | Slicer only |
| Sectors / Sub-sectors / Work types | 10 / 25 / 6 | Distinct values in each field | Charts and slicers |
| LGAs covered | 21 | Distinct count of LGA | Treemap |

## 10. Analysis Performed

### 10.1 Sector Analysis

Roads and Transport is the largest sector with a third of all projects. Together with Health and Education and Skills it accounts for **127 projects (64.8%)**.

| Sector | Projects | Share | Completed | In progress | Completion rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| Roads and Transport | 66 | 33.7% | 5 | 61 | 7.6% |
| Health | 35 | 17.9% | 31 | 4 | 88.6% |
| Education and Skills | 26 | 13.3% | 19 | 7 | 73.1% |
| Drainage and Erosion | 17 | 8.7% | 0 | 16 | 0.0% |
| Water | 16 | 8.2% | 16 | 0 | 100% |
| Public Buildings and Utilities | 16 | 8.2% | 6 | 10 | 37.5% |
| Recreation and Environment | 7 | 3.6% | 0 | 7 | 0.0% |
| ICT and Governance | 7 | 3.6% | 0 | 7 | 0.0% |
| Markets and Commerce | 5 | 2.6% | 1 | 4 | 20.0% |
| Agriculture | 1 | 0.5% | 0 | 1 | 0.0% |
| **Total** | **196** | **100%** | **78** | **117** | **39.8%** |

> **Note:** Drainage and Erosion includes the one project in procurement, so its row shows 17 projects but 16 completed or in progress.

- Water, Health and Education and Skills have the strongest completion rates: **100%, 88.6% and 73.1%**.
- Roads and Transport, the largest sector, has completed only **5 of 66** projects.
- Drainage and Erosion, Recreation and Environment, ICT and Governance and Agriculture have **no completed project**.

### 10.2 Sub-sector, Work Type and Ownership Analysis

**By work type:** New Construction leads with 122 projects (62.2%), 46 of them completed (37.7%). It is followed by Rehabilitation / Reconstruction (23; 7 completed), Renovation / Upgrade (21; 18 completed), Programme / Service (16; 7 completed), Reclamation / Erosion Control (8; none completed) and Installation / Supply (6; none completed).

**By sub-sector:** The top sub-sectors are:

| Rank | Sub-sector | Projects | Share |
| ---: | --- | ---: | ---: |
| 1 | Road | 57 | 29.1% |
| 2 | Primary Health Care | 22 | 11.2% |
| 3 | School Infrastructure | 21 | 10.7% |
| 4 | Water Scheme | 16 | 8.2% |
| 5 | Government Building | 10 | 5.1% |
| 6 | Erosion Control | 8 | 4.1% |
| 7 | Recreation / Public Space | 6 | 3.1% |
| 7 | Hospital | 6 | 3.1% |

The first five sub-sectors account for 126 projects (64.3%). Four sub-sectors have only one project: Transport Terminal, Agricultural Facility, Road Safety and Beautification.

**By ownership:** Public sector has 126 projects (28 completed, 22.2%), health sector 37 (32, 86.5%), educational sector 24 (18, 75.0%), commercial sector 6 and agricultural sector 3 (none completed). Ownership differs from Sector: for example, the health sector ownership group has 37 projects while the Health sector has 35.

### 10.3 Yearly Analysis

| Year | Projects | Share | Completed | In progress | In procurement |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2024 | 145 | 74.0% | 73 | 72 | 0 |
| 2025 | 9 | 4.6% | 5 | 4 | 0 |
| 2026 | 42 | 21.4% | 0 | 41 | 1 |
| **Total** | **196** | **100%** | **78** | **117** | **1** |

- 2024 is by far the largest year. Half of the 2024 projects (73 of 145, 50.3%) are completed, and 72 are still in progress.
- Only 9 projects carry a 2025 code, which makes 2025 a sharp dip between two much larger years. The reason cannot be determined from this dataset.
- The 2026 projects are all still at an early stage: 41 are in progress and one is in procurement.
- Health, Water, Markets and Commerce and Agriculture projects all carry a 2024 code. The 2025 projects are mostly roads (7 of 9), and 2026 is led by Roads and Transport (24), Public Buildings and Utilities (8) and Drainage and Erosion (6).
- The `Year` field comes from the project code, so it represents the year the project was **registered**, not necessarily the year it started or finished.

### 10.4 Project Status and Schedule Analysis

| Status | Projects | Share | Schedule |
| --- | ---: | ---: | --- |
| In progress | 117 | 59.7% | Not Yet Delivered |
| Completed | 78 | 39.8% | Delivered |
| In procurement | 1 | 0.5% | Not Yet Delivered |

Schedule and status are perfectly aligned: every completed project is "Delivered" and every other project is "Not Yet Delivered" (118 projects). Schedule therefore adds no information beyond status. The single project in procurement is **PRJ-2026-000089**, the reclamation of erosion washout along the Nnewi Ukpor road in Nnewi South.

### 10.5 LGA Analysis

All 21 LGAs have at least one project, but the distribution is highly concentrated.

| LGA | Projects | Share | Completed | In progress |
| --- | ---: | ---: | ---: | ---: |
| Awka South | 69 | 35.2% | 22 | 47 |
| Aguata | 19 | 9.7% | 4 | 15 |
| Nnewi North | 13 | 6.6% | 8 | 5 |
| Anaocha | 11 | 5.6% | 9 | 2 |
| Ogbaru | 11 | 5.6% | 6 | 5 |
| Onitsha South | 9 | 4.6% | 2 | 7 |
| Idemili South | 8 | 4.1% | 4 | 4 |
| Anambra East | 8 | 4.1% | 6 | 2 |
| Oyi | 8 | 4.1% | 4 | 4 |

The other twelve LGAs have between one and six projects each.

- Awka South alone has more than a third of all projects, and the top five LGAs together hold 123 projects (62.8%).
- Awka South is led by Roads and Transport (15), Education and Skills (15) and Public Buildings and Utilities (14). All seven ICT and Governance projects and all six commercial-ownership projects are located there.
- Anaocha (9 of 11) and Anambra East (6 of 8) have the strongest completion records among the larger LGAs.
- Six LGAs have no completed project: **Anambra West, Ayamelum, Ekwusigo, Nnewi South, Onitsha North and Orumba South**.
- Three LGAs (Ekwusigo, Anambra West and Nnewi South) have only one project each.

### 10.6 Responsible MDA Analysis

| Responsible MDA | Projects | Share |
| --- | ---: | ---: |
| Ministry of Works and Infrastructure | 42 | 21.4% |
| Not Allocatted | 154 | 78.6% |

An MDA is recorded only for the 2026 projects, all 42 of which are assigned to the Ministry of Works and Infrastructure. All 154 projects from 2024 and 2025 are marked "Not Allocatted", including the 78 that are already completed. Responsibility therefore cannot be analysed for the great majority of the portfolio.

## 11. Dashboard Development

The Power BI report has three pages with a consistent **green and gold** color scheme.

### Page 1: Title page

A branded cover titled "Anambra State Government", a short description of the analysis and a **"View Dashboard"** button that navigates to the main dashboard.

![title](https://github.com/ojigwejoyonyii/Anambra_State_Project_Analysis/blob/main/Image/TITLE%20PAGE.PNG)

### Page 2: Main dashboard

- **KPI cards (four):** total projects, projects completed, projects in progress and projects in procurement.
- **Projects carried out per year:** combined column and line chart.
- **Projects based on sector:** clustered bar chart of the ten sectors.
- **Projects carried out in each local government area:** treemap.
- **Slicers:** Year, Status, Work Type and Ownership.
  
![Dashboard1](https://github.com/ojigwejoyonyii/Anambra_State_Project_Analysis/blob/main/Image/DASHBOARD%201.PNG)

### Page 3: Detail dashboard

- **Project status:** pie chart showing the share of In progress, Completed and In procurement projects.
- **Project sub-sector categorisation:** clustered bar chart.
- **Projects categorised by ownership:** clustered column chart, which actually plots the Ownership field.
- **Slicers:** Year, Sector, Responsible MDA and Status.

![dashboard2](https://github.com/ojigwejoyonyii/Anambra_State_Project_Analysis/blob/main/Image/DASHBOARD%202.PNG)

### Build approach

1. Load and clean the data in Power Query.
2. Create the DAX measures.
3. Build each visual on a 1920 × 1080 canvas.
4. Apply a consistent color palette and titles.
5. Add page navigation from the title page to the dashboard.

**Interactivity:** slicers filter each dashboard page, and selecting an element in a chart cross-filters the other visuals. For example, selecting "Awka South" in the treemap shows that LGA's totals and its split by sector and year.

## 12. Key Findings and Insights

1. **The register holds 196 projects**, of which 78 (39.8%) are completed, 117 (59.7%) are in progress and 1 is in procurement.
2. **Roads are the single largest focus:** Roads and Transport has 66 projects (33.7%), of which only 5 are completed.
3. **Water, health and education deliver best:** completion rates are 100%, 88.6% and 73.1%.
4. **New construction dominates:** 122 projects (62.2%), while renovation and upgrade work has the highest completion rate (18 of 21).
5. **Several sectors have nothing completed:** Drainage and Erosion, Recreation and Environment, ICT and Governance and Agriculture.
6. **2024 is the core of the portfolio:** 145 projects (74.0%), of which 72 are still in progress.
7. **There is a dip in 2025** (9 projects) followed by a rebound in 2026 (42 projects).
8. **Projects are concentrated geographically:** Awka South holds 35.2% and the top five LGAs hold 62.8%, while six LGAs have no completed project.
9. **Responsibility is mostly unrecorded:** 78.6% of projects have no allocated MDA.

## 13. Recommendations

> The recommendations below are based on a project-count view of the portfolio. They are hypotheses to test and should be confirmed with cost, timeline and field data before action is taken.

1. **Review the backlog of 2024 projects.** Seventy-two projects registered in 2024 are still in progress, and each should be checked for the cause of delay and a revised completion date.
2. **Prioritise road and drainage delivery.** Roads and Transport has 61 projects in progress and Drainage and Erosion has no completed project.
3. **Learn from water, health and education.** Identify what has helped these sectors deliver, such as procurement practice, contractor management or funding flow, and test it on road projects.
4. **Check the sectors with no completed projects.** A status review of Recreation and Environment, ICT and Governance and Agriculture would show whether they are on track.
5. **Review geographic balance.** Compare the concentration in Awka South with the needs of LGAs with no completed project: Onitsha North, Orumba South, Ayamelum, Ekwusigo, Anambra West and Nnewi South.
6. **Complete the MDA allocation.** Record the responsible MDA for all 154 unallocated projects so that accountability can be tracked.
7. **Maintain the classification.** Apply the `Work_Type`, `Sector` and `Sub_sector` lists at the point of data entry.
8. **Capture cost, date and progress data.** Cost and start dates are recorded for only one project, and progress only for the 42 projects from 2026.

## 14. Project Limitations

- **Counts, not value:** The analysis measures the number of projects. A road and a small renovation each count as one, and no conclusion about spending can be drawn.
- **Status only for progress:** Progress and date fields are not in the model, so "In progress" covers everything from just started to nearly finished, and delays cannot be measured.
- **Year means code year:** The year is taken from the project code and is not a confirmed start or completion date. The status figures are a snapshot.
- **One project has no location** (`PRJ-2026-000069`) and is marked "N/A" in the model.
- **Incomplete MDA data:** 78.6% of projects have no recorded MDA, so no meaningful MDA comparison is possible.
- **Descriptive analysis only:** The work identifies patterns but does not test statistical significance or forecast completion.

## 15. Tools

| Tool or feature | Use in the project |
| --- | --- |
| Microsoft Excel | Source workbook, cleaning and classification |
| Power BI Desktop | Data modelling, DAX and report development |
| Power Query (M language) | Type setting, column removal, value replacement and year extraction |
| DAX | Measures for project counts and status |
| Power BI visuals | Cards, slicers, pie, bar, column, combo and treemap visuals |
| Page navigation button | Moves the viewer from the title page to the dashboard |
| Microsoft Word / Claude Docs | Project documentation |

## 16. Project Workflow

1. **Understand the data:** Open the source workbook, count rows and columns, and review the categories and period.
2. **Classify:** Clean the labels and assign `Work_Type`, `Sector` and `Sub_sector` in the workbook.
3. **Connect and clean:** Load the "cleaned project 2024-2026" sheet into Power Query and set data types.
4. **Trim:** Remove the progress, year and empty columns and relabel unassigned MDAs.
5. **Enrich:** Extract the year from the project code to create the `Year` field.
6. **Model:** Create the DAX measures for total and status counts.
7. **Visualize:** Build the cards, charts, treemap and slicers.
8. **Assemble:** Arrange the visuals on the title page and two dashboard pages, with navigation.
9. **Interpret:** Draw out the findings and recommendations.
10. **Document:** Record the method, results and limitations.

```mermaid
flowchart LR
    A[Source Workbook] --> B[Classify in Excel]
    B --> C[Power Query Cleaning]
    C --> D[Year Extraction]
    D --> E[DAX Measures]
    E --> F[Power BI Dashboard]
    F --> G[Findings and Recommendations]
```

## 17. Report Structure

The Power BI file (`Anambra_State_Project_Analysis.pbix`) contains one data table (plus Power BI's automatic date tables), four measures and three report pages.

| # | Item | Contents |
| ---: | --- | --- |
| 1 | `cleaned project 2024-2026` (table) | 196 projects with 13 columns |
| 2 | Measures | Number of Projects, projects completed, projects in progress, projects in procurement |
| 3 | Page 1: Title page | Cover banner, description and "View Dashboard" button |
| 4 | Page 2: Dashboard | Four KPI cards, projects per year, sector bars, LGA treemap and slicers |
| 5 | Page 3: Dashboard | Status pie chart, sub-sector bars, ownership columns and slicers |

## 18. Conclusion

The project turned a 196-project register into a clean, consistently classified dataset, a set of reconciled KPIs and an interactive Power BI report. Roads and Transport, Health and Education and Skills are the main areas of activity. Delivery is strongest in water, health and education and weakest in roads and drainage. Projects are heavily concentrated in Awka South, and responsibility is recorded for only about one project in five.

The clearest opportunities are to clear the backlog of 2024 projects, speed up road and drainage works, review the spread across LGAs and complete the MDA records. The main limitation is that the analysis counts projects and cannot yet speak to cost, physical progress or timeliness.

## Appendix A: Data Dictionary

**`cleaned project 2024-2026`** (13 columns in the model)

| Column | Data type | Description | Origin |
| --- | --- | --- | --- |
| `Code` | Text | Unique project code in the form `PRJ-YEAR-NUMBER` | Original |
| `Title` | Text | Name or description of the project | Original (cleaned) |
| `Work_Type` | Text | What was done (6 values) | Classified |
| `Sector` | Text | Area of public service (10 values) | Classified |
| `Sub_sector` | Text | Type of asset or service (25 values) | Classified |
| `Ownership` | Text | Original source sector group (5 values) | Original (renamed) |
| `Status` | Text | Completed, In progress or In procurement | Original |
| `Schedule` | Text | Delivered or Not Yet Delivered | Original (blanks replaced) |
| `LGA` | Text | Local government area (21 values) | Original (blank replaced) |
| `Location` | Text | Town or community, LGA and state | Original |
| `Responsible MDA` | Text | Ministry of Works and Infrastructure, or Not Allocatted | Original (relabelled) |
| `Full Date` | Date | 1 January of the year in the project code | Calculated |
| `Year` | Integer | Year in the project code: 2024, 2025 or 2026 | Calculated |

**Fields not in the model:** Category, Sub_category, the empty duplicate Sector column, Approved cost (NGN), Started, Target completion, Completed, Last update and Progress (%).

---

## 👤 Author

**Joy Onyinye**
Data Analyst | Power BI · Excel · DAX · Power Query
