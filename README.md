# HR Dashboard: Workforce Overview in Tableau

> A two-page interactive Tableau dashboard that helps HR managers see who works in the company, where, how they are paid, and how the workforce changes over time.

![HR Summary](https://github.com/molnrjanos/HRDashboard/blob/main/images/HR_project_image_01.png)


## Why I built this

My Excel dashboards taught me how to structure a KPI model by hand. With this project I wanted to learn what a dedicated BI tool does differently and how quickly I could turn raw records into something a manager could explore on their own.

I followed **Baraa Khatib Salkinni**'s HR dashboard course to learn Tableau's workflow and its design conventions. Then I built the workbook myself, calculation by calculation. HR data was also a good change for me. After working mostly with financial data, it was useful to see the same analytical thinking (headcount as the "balance", hires and terminations as the "flows") in a people context.

---

## The two pages

### 1. HR Summary: the big picture
| Section | What it answers |
|---|---|
| **Overview** | How many employees do we have? Number cards for *Active*, *Hired* and *Terminated*, plus hiring and termination trends by year |
| **Demographics** | Gender split, age groups, education levels, and how education relates to gender and age |
| **Income** | How salary relates to age and to education level |
| **Geographics** | HQ (New York) vs. branches, a state map, and headcount by city |
| **Departments & Job Titles** | Where people work, with the largest groups highlighted |
| **Performance** | Education level vs. performance rating |

### 2. HR Details: the employee list
A searchable record-level table with name, department, job title, gender, age, education, salary, hire date and length of employment. It's for when the summary raises a question and you need to find the people behind it.

---

## How it works

**Data:** one employee table (`HumanResources.csv`, stored as a Hyper extract) with 14 fields: ID, name, gender, birth date, education, department, job title, salary, performance rating, state, city, hire date and termination date. The data is **synthetic**: generated with ChatGPT and the Python **Faker** library, so it contains no real personal information.

**Calculated fields I wrote:**

| Field | Logic |
|---|---|
| `Total Active` / `Total Hired` / `Total Terminated` | Conditional `COUNT`s based on whether `Termdate` is null |
| `% Total Hired` / `% Total Terminated` | Table calculations: share of `TOTAL()` |
| `Status` | Hired vs. Terminated flag |
| `Age` and `Age Groups` | `DATEDIFF` from birth date, then bucketed (<25, 25–34, …) |
| `Length of Hire` | Years from hire date to today, or to the termination date for leavers |
| `Location` | `CASE` statement: New York = HQ, everything else = Branch |
| `Highlight Max`, `Rank Top 1/2` | `WINDOW_MAX` and `RANK` so the largest categories stand out automatically |
| `Full Name` | String concatenation for the detail view |

**Interactivity:**
- **Chart-as-filter actions:** click a gender, department, state or age group and the rest of the dashboard filters to match
- **Collapsible filter panel** opened with a toggle icon, so the canvas stays clean
- **Custom navigation buttons** to switch between Summary and Details
- **Rich tooltips** with dynamic text (e.g. *"The average salary of <Department> is …"*)
- **Info panel** with how-to-use instructions, plus image/PDF export buttons
- Fixed 1400×800 layout designed for a desktop screen

---

## What this project shows about how I work

- **Learning a new tool fast:** I went from Excel-only to a finished, publishable Tableau dashboard, and I understand the calculations rather than just copying them.
- **Analytical framing:** I treat headcount like a stock and hires and terminations like flows, the same thinking as in financial analysis.
- **Tableau skills:** calculated fields, LOD-style table calculations (`TOTAL`, `WINDOW_MAX`, `RANK`), dashboard actions, map visuals, custom navigation and UX icons.
- **Working with data responsibly:** I used synthetic data because real HR data is sensitive.

---

## How to use it

- **Online:** open the Tableau Public link above, no install needed
- **Offline:** download `HR_Dashboard.twbx` and open it in Tableau Desktop or the free Tableau Public app
- Start on **HR Summary**, click any chart to filter, then switch to **HR Details** to see the matching employees

---

## What's next

- [ ] Add an **attrition rate** KPI and tenure-based retention analysis
- [ ] Build a **salary equity** view (pay gaps by gender and education within the same job title)
- [ ] Load the data into **SQL** and connect Tableau to the database instead of a CSV
- [ ] Use **Python** to generate a larger, more realistic dataset with Faker

---


  ![](https://github.com/molnrjanos/HRDashboard/blob/main/images/HR_project_image_02.png)
