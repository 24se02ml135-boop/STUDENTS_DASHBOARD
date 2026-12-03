<div align="center">

# -- ! Student Performance Dashboard ! --
### *An Interactive Power BI Report for Academic, Attendance, Behavior & Demographic Analysis of 1,000 Students*

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Modeling-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![Data Visualization](https://img.shields.io/badge/Data-Visualization-B84A3A?style=for-the-badge)](https://powerbi.microsoft.com/)

<br/>

> *"Every student is a story — a good dashboard helps us read it before the final exam."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [🧬 Data Model](#-data-model)
- [📈 KPI Cards](#-kpi-cards)
- [🎛️ Interactive Filters](#️-interactive-filters)
- [🧩 Report Pages](#-report-pages)
- [📊 Sample Output](#-sample-output)
- [🖼️ Screenshots](#️-screenshots)
- [🛠️ Tech Stack](#️-tech-stack)
- [🏆 Advantages](#-advantages)
- [🔑 Key Insights](#-key-insights)
- [🚀 How to Use](#-how-to-use)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

The **Student Performance Dashboard** is an interactive **Power BI** report that brings together **academic scores, attendance records, behavior logs and student demographics** for **1,000 students across 12 classes**. Users can slice the data by **Class, Gender, Subject, Term, Attendance Status, Behavior Type, Section and Student Name** with one click — no formulas or extra queries required.

The report contains **three pages**, each reachable from the **Main Menu** on the left sidebar:

1. **Academic Performance** — scores and pass rates by subject, term and class
2. **Attendance & Behavior** — attendance trends and behavior distribution
3. **Student Profile** — gender split, class strength and a searchable student table

This project is designed to:
- Demonstrate a practical **business intelligence workflow**: load → model → measure → visualize → interpret
- Summarize academic health through **headline KPIs** (Total Students, Average Score %, Pass Rate, Total Subjects)
- Track **attendance and behavior** patterns month by month and class by class
- Provide **interactive slicers** so that every visual on a page updates together
- Offer a student-level **detail table** for look-up and drill-down

---

## 🎯 Problem Statement

> **Objective:** Design and develop an interactive Power BI dashboard that analyzes student data and answers key questions — *How are students performing? Who is attending regularly? Which classes and subjects need attention?*

The dashboard must show overall KPIs, break performance down by subject, term and class, track attendance and behavior, and expose student-level records.

| 📂 Module | 📄 Type | 🔍 Description |
|-----------|---------|----------------|
| KPI Cards | Summary | Total Students, Average Score %, Pass Rate, Total Subjects |
| Average Score by Subject | Column Chart | Score comparison across Math, Science, English, History and Geography |
| Pass Rate by Subject | Bar Chart | Pass percentage for each of the five subjects |
| Average Score by Term | Line Chart | Score movement across Term 1, Term 2 and Term 3 |
| Average Score by Class | Column Chart | Score comparison across Classes 1 – 12 |
| Attendance Status | Pie Chart | Present vs Absent share |
| Behavior Distribution | Donut Chart | Share of each behavior type out of 6,500 records |
| Attendance Trend | Line Chart | Monthly attendance rate, June 2024 – June 2025 |
| Student Details | Table | StudentID, Name, Gender, Class and Section |

The goal is to demonstrate **practical use of Power BI** — data modeling, DAX measures, visual design, navigation and interactivity — through one clean, easy-to-read report.

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 📊 **KPI Cards on Every Page** | Headline numbers with icons that update with the slicers |
| 📚 **Subject Analysis** | Average score and pass rate for all five subjects |
| 📅 **Term Comparison** | Line chart showing how scores move from Term 1 to Term 3 |
| 🏫 **Class-wise View** | Score, attendance and strength compared across 12 classes |
| 🗓️ **Monthly Attendance Trend** | 13-month attendance line with data labels |
| 🎭 **Behavior Distribution** | Donut chart for Disruptive, Late, Helpful, Participative and Absent without notice |
| 👥 **Gender Distribution** | Male vs Female split of the student body |
| 🔎 **Student Details Table** | Searchable table filtered by Class, Gender, Section and Student Name |
| 🧭 **Sidebar Navigation** | Main Menu with icons to switch between the three pages |
| 🎛️ **Page-wise Slicers** | Four dropdown filters on each page |
| 🎨 **Consistent Theme** | Red & white colour palette with the Red & White Institute logo |
| 🖱️ **Cross-Filtering** | Clicking a bar or slice updates every related visual |

---

## 🏗️ Project Structure

```
📦 student-performance-dashboard/
│
├── 📄 Student_Performance_Dashboard.pbix   ← Power BI report file (data model + 3 report pages)
├── 🖼️ screenshots/
│   ├── ACADEMIC_PERFORMANCE.png             ← Page 1 screenshot
│   ├── ATTENDANCE_BEHAVIOR.png              ← Page 2 screenshot
│   └── STUDENT_PROFILE.png                  ← Page 3 screenshot
│
└── 📄 README.md                             ← Project documentation
```

---

## 🔄 Project Workflow

```
Project Start
      │
      ▼
┌─────────────────────────────┐
│   Import Student Data       │  ← Students, Scores, Attendance, Behavior tables
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Clean & Model Data        │  ← Power Query: types, columns, relationships
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Create Measures           │  ← Average Score %, Pass Rate, Attendance %, etc.
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Design Visuals            │  ← KPI cards, charts, table, slicers
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Add Navigation & Filters  │  ← Sidebar menu, slicers, cross-filtering
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Analyze & Interpret       │  ← Read insights from the final dashboard
└────────────┬────────────────┘
             │
             ▼
      Publish / Share Report ✅
```

---

## 🧬 Data Model

The report is built on **four tables** that are linked through the student identifier.

| Table | Key Fields | Used In |
|-------|-----------|---------|
| **`Students`** | `StudentID`, `Name`, `Gender`, `Class`, `Section` | Profile page, Class / Gender / Section / Name slicers |
| **`Scores`** | `StudentID`, `Subject`, `Term`, Score | Academic Performance page |
| **`Attendance`** | `StudentID`, `Date`, `Status` | Attendance & Behavior page |
| **`Behavior`** | `StudentID`, `BehaviorType` | Behavior Distribution, Behavior Count |

**DAX Measures:**

| Measure | Purpose |
|---------|---------|
| `Total Students` / `Total Students Display` | Count of students (display version used on cards) |
| `Average Score %` | Average marks percentage |
| `Pass Rate` | Share of scores that are a pass |
| `Total Subjects` | Distinct count of subjects |
| `Attendance %` | Share of records marked Present |
| `Absent Rate` | Share of records marked Absent |
| `Behavior Count` / `Behavior Count Display` | Number of behavior records |
| `Male Students` / `Female Students` | Gender-wise student counts |
| `Total Classes` | Distinct count of classes |

**Key Concepts Used:**

| Concept | Detail |
|---------|--------|
| Star-style Model | One student table linked to Scores, Attendance and Behavior |
| Measures | DAX measures for averages, rates and counts |
| Cross-Filtering | Slicers and charts filter each other automatically |
| Date Hierarchy | Year → Month axis on the attendance trend |
| Page Navigation | Sidebar menu to move between the three pages |

---

## 📈 KPI Cards

> Each page shows four headline numbers at the top that update with the slicers.

**Page 1 — Academic Performance**

| KPI | Value on Dashboard |
|-----|--------------------|
| 👥 **Total Students** | **1,000** |
| 📈 **Average Score %** | **49.87%** |
| ✅ **Pass Rate** | **65.04%** |
| 📖 **Total Subjects** | **5** |

**Page 2 — Attendance & Behavior**

| KPI | Value on Dashboard |
|-----|--------------------|
| 👥 **Total Students** | **1,000** |
| 🗓️ **Attendance Rate** | **90.05%** |
| ❌ **Absent Rate** | **9.95%** |
| 📋 **Behavior Count** | **6,500** |

**Page 3 — Student Profile**

| KPI | Value on Dashboard |
|-----|--------------------|
| 👥 **Total Students** | **1,000** |
| 👦 **Male Students** | **525** |
| 👧 **Female Students** | **475** |
| 🏫 **Total Classes** | **12** |

---

## 🎛️ Interactive Filters

| Page | Slicers |
|------|---------|
| 📚 **Academic Performance** | Class · Gender · Subject · Term |
| 🗓️ **Attendance & Behavior** | Class · Gender · Attendance Status · Behavior Type |
| 👤 **Student Profile** | Class · Gender · Section · Student Name |

All slicers are **dropdowns** with an *All* default. Selecting a value instantly refreshes the KPI cards and every chart on that page.

---

## 🧩 Report Pages

### 📄 Page 1 — Academic Performance

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Total Students / Average Score % / Pass Rate / Total Subjects | Card | Measures | Headline KPIs |
| **Average Score by Subject** | Column Chart | `Subject` × `Average Score %` | Compare subject performance |
| **Pass Rate by Subject** | Bar Chart | `Subject` × `Pass Rate` | See which subjects have more passes |
| **Average Score by Term** | Line Chart | `Term` × `Average Score %` | Track progress across terms |
| **Average Score by Class** | Column Chart | `Class` × `Average Score %` | Compare classes 1 – 12 |
| Class, Gender, Subject, Term | Slicer | `Students`, `Scores` fields | Filter the full page |

### 📄 Page 2 — Attendance & Behavior

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Total Students / Attendance Rate / Absent Rate / Behavior Count | Card | Measures | Headline KPIs |
| **Attendance Status** | Pie Chart | `Status` × `Attendance %` | Present vs Absent split |
| **Behavior Distribution** | Donut Chart | `BehaviorType` × `Behavior Count` | Share of each behavior type |
| **Attendance Trend (Monthly)** | Line Chart | `Date` (Year, Month) × `Attendance %` | Spot monthly highs and lows |
| **Attendance Rate by Class** | Column Chart | `Class` × `Attendance %` | Compare classes 1 – 12 |
| Class, Gender, Attendance Status, Behavior Type | Slicer | `Students`, `Attendance`, `Behavior` fields | Filter the full page |

### 📄 Page 3 — Student Profile & Demographics

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Total Students / Male / Female / Total Classes | Card | Measures | Headline KPIs |
| **Gender Distribution** | Donut Chart | `Gender` × `Total Students` | Male vs Female share |
| **Students by Class** | Column Chart | `Class` × `Total Students` | Class strength |
| **Student Details** | Table | `StudentID`, `Name`, `Gender`, `Class`, `Section` | Student-level look-up |
| Class, Gender, Section, Student Name | Slicer | `Students` fields | Filter the full page |

---

## 📊 Sample Output

**Academic Performance — Chart Values**

| Subject | Avg Score | Pass Rate | | Term | Avg Score |
|---|---|---|---|---|---|
| Math | 50.78% | 65.74% | | Term 1 | 49.73% |
| Science | 49.96% | 65.58% | | Term 2 | 49.62% |
| English | 49.82% | 65.39% | | Term 3 | 50.26% |
| History | 49.55% | 64.71% | | | |
| Geography | 49.24% | 63.80% | | | |

**Class-wise Average Score & Attendance Rate**

| Class | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|-------|---|---|---|---|---|---|---|---|---|----|----|----|
| Avg Score % | 49.59 | 50.09 | 50.79 | 49.70 | 49.95 | 50.00 | 49.25 | 49.65 | 49.75 | 50.05 | 50.50 | 48.93 |
| Attendance % | 90.15 | 89.68 | 89.69 | 90.18 | 89.71 | 90.02 | 89.99 | 90.47 | 89.67 | 90.30 | 90.55 | 90.25 |
| Students | 99 | 82 | 91 | 88 | 78 | 87 | 70 | 76 | 89 | 88 | 75 | 77 |

**Behavior Distribution (6,500 records)**

```
Disruptive           : 20.51%
Late                 : 20.03%
Helpful              : 19.98%
Participative        : 19.91%
Absent without notice: 19.57%
```

**Monthly Attendance Trend**

```
2024:  Jun 90.07 | Jul 90.09 | Aug 90.37 | Sep 90.01 | Oct 90.34 | Nov 89.75 | Dec 89.53
2025:  Jan 89.91 | Feb 90.28 | Mar 90.54 | Apr 89.60 | May 90.21 | Jun 89.87
```

**Sample Rows from Student Details**

| StudentID | Name | Gender | Class | Section |
|-----------|------|--------|-------|---------|
| S0001 | Lara Simmons | Female | 10 | A |
| S0002 | Brenda Peters | Female | 4 | C |
| S0003 | Carlos Carlson | Male | 1 | A |
| S0004 | Jeffrey Giles | Male | 5 | B |
| S0005 | Stephen Medina | Male | 9 | A |
| S0006 | Theodore Joseph | Male | 4 | C |

---

## 🖼️ Screenshots

**Page 1 — Academic Performance**

![Academic Performance](screenshots/ACADEMIC_PERFORMANCE.png)

**Page 2 — Attendance & Behavior**

![Attendance & Behavior](screenshots/ATTENDANCE_BEHAVIOR.png)

**Page 3 — Student Profile**

![Student Profile](screenshots/STUDENT_PROFILE.png)

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 📊 **Power BI Desktop** | Latest | Report building, visuals and publishing |
| 🔧 **Power Query** | Built-in | Data loading and cleaning |
| 🧮 **DAX** | Built-in | Measures for averages, rates and counts |
| 📁 **Student Dataset** | CSV / Excel | Students, scores, attendance and behavior data |
| 🎨 **Custom Theme** | Red & White | Institute colour scheme, icons and logo |

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Covers the complete Power BI workflow in a simple three-page report |
| 👀 **At-a-Glance Insights** | KPIs and charts answer the main academic questions in seconds |
| 🎛️ **Interactive** | Slicers let teachers and admins explore without any technical skill |
| 🔍 **Student-Level Drill-Down** | Profile page links class-level numbers back to individual students |
| 🧭 **Easy Navigation** | Sidebar menu keeps all three pages one click away |
| 🔄 **Reusable Template** | Can be reused with any school dataset of a similar shape |
| 🎨 **Clean Design** | Consistent colours, icons and layout make the report easy to read |

---

## 🔑 Key Insights

- The overall **Average Score is 49.87%** with a **Pass Rate of 65.04%** across 1,000 students and 5 subjects — there is clear room for academic improvement.
- **Math** leads with the highest average score (**50.78%**) and pass rate (**65.74%**), while **Geography** is the lowest on both (**49.24%** and **63.80%**).
- Subject scores are very close to each other (about **1.5 percentage points** between highest and lowest), so no single subject is a major outlier.
- Scores **dipped slightly in Term 2 (49.62%)** and then **rose to 50.26% in Term 3**, the best term of the year.
- **Class 3 (50.79%)** has the highest average score, while **Class 12 (48.93%)** has the lowest.
- Overall **attendance is 90.05%** and the absent rate is **9.95%** — roughly 1 in 10 student-days is missed.
- Monthly attendance stays in a narrow band: peak in **March 2025 (90.54%)**, lowest in **December 2024 (89.53%)**, with another dip in **April 2025 (89.60%)**.
- Class attendance ranges from **89.67% (Class 9)** to **90.55% (Class 11)**, so no class has a serious attendance problem.
- Behavior is spread almost evenly across five types (**19.57% – 20.51%**). **Disruptive** is the most frequent at **20.51%**, which is slightly higher than **Helpful (19.98%)** and **Participative (19.91%)** — positive and negative behaviors are about equal.
- The student body is **52.5% male (525)** and **47.5% female (475)**.
- **Class 1** is the largest (**99 students**) and **Class 7** the smallest (**70 students**).
- Overall, the project shows a complete workflow of **data loading → modeling → KPI creation → visualization → insight**, useful for practical education analytics.

---

## 🚀 How to Use

1. Download or clone this repository.
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows).
3. Open `Student_Performance_Dashboard.pbix`.
4. Use the **Main Menu** on the left to switch between *Academic Performance*, *Attendance & Behavior* and *Student Profile*.
5. Use the **Class, Gender, Subject, Term** (and other) slicers to filter each page.
6. Click any bar or slice in a chart to cross-filter the other visuals.
7. On the *Student Profile* page, use **Student Name** or **Section** to look up individual students.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👤 Author

<div align="center">

### Aastha Chodvadiya

[![GitHub](https://img.shields.io/badge/GitHub-yourhandle-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/24se02ml135-boop/python-project)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chodvadiya-aastha-8b79a4418/)

> *"Every dashboard starts with a single question — answer it clearly, and the rest follows."*

**🎓 Role:** Junior Data Analyst | Power BI & Python Enthusiast \
**📍 Location:** India \
**🛠️ Skills:** Power BI · DAX · Power Query · Python · Pandas · Data Analysis · Data Visualization

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 🏫 **Red & White Institute of Engineering & Technology** — Training and project guidance
- 📊 [Power BI Official Documentation](https://learn.microsoft.com/en-us/power-bi/) — Report building, visuals and slicers
- 🧮 [DAX Guide](https://dax.guide/) — Measures and aggregation reference
- 🔧 [Power Query Documentation](https://learn.microsoft.com/en-us/power-query/) — Data cleaning and transformation
- 🧠 [GeeksForGeeks — Power BI](https://www.geeksforgeeks.org/power-bi/) — Concept and practice reference
- 💬 [Microsoft Fabric Community](https://community.fabric.microsoft.com/) — Problem-solving support

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: December 2026*

</div>
