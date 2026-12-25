# What Drives Student Success in Online Learning?

**Course:** CST2111 Data Visualization, Algonquin College (Fall 2026)

**Team 2:** Hasan Fayad (Team Lead), Adimchinobi Chima, Dogukan Tutak

**Tools:** Power BI Desktop, Power Query, DAX, Microsoft Excel

## Overview
Many students in online courses fail or withdraw, and instructors often notice too late. This project uses Power BI to find which demographic, engagement and assessment factors are linked to students failing or withdrawing, and presents the results in a five-page interactive dashboard that educators can use to spot at-risk students early.

## Dataset
[Open University Learning Analytics Dataset (OULAD)](https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset) from the UCI Machine Learning Repository (CC BY 4.0): 32,593 course registrations from seven modules in 2013–2014, in seven tables. The raw data is not included because of its size.

## Approach
1. **Data quality checks:** profiled all seven raw tables, including 10.6 million activity rows, and logged every issue in an evidence workbook.
2. **Cleaning:** cleaned the data in Power Query and reduced the seven tables to four.
3. **Data model:** built a star schema with Registrations at the centre.
4. **DAX measures:** 16 measures, such as at-risk %, pass rate, withdrawal rate and average score.
5. **Validation:** 25 checks on the final model, all passed.
6. **Dashboard:** five pages (Overview, Socio-demographics, Engagement, Academic Performance, Early Warning) with synced course and semester slicers.

## Dashboard

**Overview**
![Overview page](01_Overview.png)

**Socio-demographics**
![Socio-demographics page](02_Socio_demographic.png)

**Engagement**
![Engagement page](03_Engagement.png)

**Academic Performance**
![Academic Performance page](04_Academic.png)

**Early Warning**
![Early Warning page](05_Early_Warning.png)

**Data model (star schema)**
![Power BI data model](06_Data_Model.png)

## Key results
- 52.8% of registrations ended in Fail or Withdrawn.
- Students with no online activity in the first four weeks were 95.6% at risk, compared with 31.9% for highly active students.
- Students who did not submit the first assignment were 99.9% at risk.
- Students with no formal qualifications were 70.3% at risk, compared with 34.5% for postgraduates.
- Gender showed almost no difference (53.8% vs 51.6%).

## My role (Hasan Fayad)
- Team lead
- Data quality checks and evidence workbook
- Shared DAX measures used on all pages
- Dashboard style guide (colours, reference lines and chart titles)
- Socio-demographics and Early Warning pages

## Files
| File | Description |
|---|---|
| `Team2_Final.pbix` | Power BI dashboard |
| `Dax_Measures.txt` | All DAX measures |
| `Team2_IEEE_Paper.pdf` | Research paper |
| `01_Overview.png` to `05_Early_Warning.png` | Screenshots of the 5 dashboard pages |
| `06_Data_Model.png` | Star schema data model |
