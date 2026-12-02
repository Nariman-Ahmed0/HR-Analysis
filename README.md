# HR Workforce Analytics Dashboard

An Excel dashboard that turns HR records of **22,214 employees** into one linked report. It answers 29 business questions on workforce composition, diversity, hiring, turnover, tenure and location. Every chart comes with a key insight that explains what it shows, a possible reason, and a suggested action.

![Cover](Screenshots/Cover.png)

## Dashboard Pages

| Page | What it shows |
|---|---|
| Cover | Title, project description and navigation buttons |
| Introduction | About the dashboard, page guide, definitions and data notes |
| Summary | 6 KPIs, headcount trend, workforce status and key takeaways |
| Workforce Composition | Departments, gender, age groups, job titles |
| Diversity & Inclusion | Race and ethnicity, gender mix, turnover by race |
| Hiring Trends | Hires per year, hires by department, remote vs headquarters, age at hire |
| Attrition & Turnover | Exits per year, turnover by department, gender, age and job title |
| Tenure & Retention | Tenure at exit, average tenure, age at hire vs tenure |
| Geography & Location | Headquarters vs remote, states, turnover by state |
| Deep Dive: Roles & Mix | Job titles per department, female share by title, headquarters vs remote mix |
| Deep Dive: Time & Place | Hiring 2018 vs 2020, remote turnover, cities |
| Strategic Synthesis | Findings ranked by priority, recommended actions, extra data needed |
| Question Map | Where each of the 29 questions is answered |

## Key Findings

- **Hiring stops in 2020.** The last hire date is 13 December 2020. Year-end headcount fell from 20,316 (2020) to 19,424 (2025), a 4.4% drop.
- **Turnover is 13.2%** (2,925 of 22,214 employees) and broad-based. Departments, genders, age groups and states differ by only 1 to 3 points.
- **Turnover hot spots are specific roles**, such as Junior Trainer (19.3%) and Customer Success Manager (19.2%), and the Legal department (16.7%).
- **People leave mid-career, not early.** 77.3% of leavers had 4 or more years of tenure, the peak year is year 4, and only 8.9% leave in the first year.
- **The workforce is ageing.** 43.1% are aged 45 to 61, and only 15.8% are aged 24 to 29.
- **Remote staff (24.8%) leave less** than headquarters staff (12.4% vs 13.4% turnover), but 75.9% of all employees are in Cleveland.

## Screenshots

### Summary
![Summary](Screenshots/Summary.png)

### Workforce Composition
![Workforce](Screenshots/Workforce.png)

### Diversity & Inclusion
![Diversity](Screenshots/Diversity.png)

### Hiring Trends
![Hiring](Screenshots/Hiring.png)

### Attrition & Turnover
![Attrition](Screenshots/Attrition.png)

### Tenure & Retention
![Tenure](Screenshots/Tenure.png)

### Geography & Location
![Geography](Screenshots/Geography.png)

### Deep Dive: Roles & Mix
![Deep Dive Roles](Screenshots/DeepDive_Roles.png)

### Deep Dive: Time & Place
![Deep Dive Time](Screenshots/DeepDive_Time.png)

### Strategic Synthesis
![Synthesis](Screenshots/Synthesis.png)

### Question Map
![Question Map](Screenshots/Question_Map.png)

## Data Notes

- The dataset has 22,214 records, with hire dates from October 2000 to December 2020. Data is as of 30 November 2026.
- **Turnover rate** = terminated employees divided by total employees.
- **Scheduled exit** = an employee still working who has a termination date in the future.
- **Data quality issue:** 25.7% of records show an age at hire under 18, and 100 of them are zero or negative. This is likely a source data error, so these records are excluded when age at hire is compared with tenure.
- Names and birth dates were removed from the data because the analysis does not need them.

## How the Workbook Is Built

- **Dashboard pages:** charts and key insights, with a navigation menu on the left side of every page.
- **Calc:** all summary tables, built with formulas (COUNTIFS and AVERAGEIFS) on the Data sheet.
- **Data:** the cleaned employee records, without names and birth dates.

## How to Use

Download `HR_Analysis.xlsx` and open it in Microsoft Excel. Start from the Cover page and use the menu on the left to move between pages. The navigation buttons work only in Excel, not in the GitHub preview.

## Files

- `HR_Analysis.xlsx`: the full dashboard workbook

## Tools

Microsoft Excel (formulas, charts, hyperlinks for navigation)
