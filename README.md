# HR Analytics for Employee Management | Power BI Dashboard
![dashboard Preview](dashboard_preview.jpg)

A 2-page interactive Power BI dashboard built as a team project during a college-arranged Power BI training program (Aug-Sep 2026).

## Overview
This dashboard helps HR teams understand their workforce at a glance: headcount, attrition, department-wise trends and employee demographics, so they can make better people decisions.

## Team
Team of 6, project reviewed and approved by our instructor.

| Member                  | Contribution |
| **Nirmal Shaw**         | Data import, Power Query cleaning, DAX measures, charts, slicers, buttons and bookmarks (Page 1) |
| **Mahendra Majhi**      | DAX measures, charts, slicers, buttons and bookmarks (Page 2) |
| **Ritika Roy**          | Design and layout (Page 1) |
| **Anurag Dutta**        | Design and layout (Page 2) |
| **Bijay Bikash Das**    | Project Report (Word) |
| **Hridarka Das**        | Project Report (Word) |

## Dataset
- Synthetic HR dataset with **2,00,000+ rows**, approved by the instructor
- Covers [employee details, departments, salary bands, attrition status, etc.]
- No real employee data is used

## Tools Used
- **Power BI Desktop**
- **Power Query** for data cleaning and transformation
- **DAX** for measures and calculations

## Dashboard Pages
**Page 1: [Workfore & Demographics Overview]**
- KPI cards: Total Headcount (179K), Avg Tenure (6 years), Female Employee Ratio (0.44), Avg Attendance Rate (92%)
- Visuals: headcount by job role, department, age group, hire year, and department by gender
- Slicers: Department, Gender, Age Group, Employment Type, Work Mode, Job Level, Tenure Band
- Navigation buttons and a reset (bookmark) button

**Page 2: [Attrition, Performance & Compensation]**
- KPI cards: Attrition Rate (18%), Total Payroll Cost ($11,424M), Avg Salary ($63K), Avg Performance Rating (3)
- Visuals: payroll by job level and employment type, attrition rate by department, attrition trend by exit year, and a department summary matrix
- Slicers for filtering by department, gender, age group, work mode and job level


## Key Insights
**Workforce & Demographics**
- **Sales and Operations are the largest teams**, with about 29K employees each, followed by IT at 26K. Legal (4K) and Administration (7K) are the smallest.
- **Mid-career employees are the majority** at about 110K of 179K (roughly 61%), while early-career staff are only about 24K. The workforce is experienced but has a thin junior pipeline.
- **Hiring has grown steadily**, from about 5K hires in the early years to about 17K by 2025.
- **Gender balance varies by department.** HR, Customer Support and Marketing have more women, while IT (0.3), R&D (0.3), Sales and Operations (0.4) skew male. The overall female ratio is 0.44.

**Attrition**
- **Overall attrition is 18%**, but it is concentrated: Customer Support (28%) and Sales (27%) are well above the rest, while Legal (8%) and Finance (10%) are the most stable.
- **Exits have risen sharply**, from near zero around 2015 to about 11K in 2025, with the steepest climb in recent years. Part of this comes from the growing headcount.
- **High-attrition teams also have the shortest tenure.** Customer Support (5.3 years) and Sales (5.4) sit below Legal (5.9), which suggests retention is a real issue there.

**Compensation & Performance**
- **Total payroll is $11,424M** with an average salary of $63K. IT ($1,892M), Sales ($1,820M) and Operations ($1,720M) account for the largest payroll costs.
- **Pay varies by department.** Legal ($75K), R&D ($72K) and IT ($72K) are highest, while Administration and Customer Support (both $53K) are lowest. Customer Support is both the lowest-paid and highest-attrition team.
- **Mid and Senior levels drive most of the payroll cost**, while Executives are a small share.
- **Performance and attendance are consistent across departments**, with ratings around 3.3 and attendance around 92%. This suggests attrition is driven by factors other than performance or attendance.

## Recommendations
- Review pay and career paths in **Customer Support and Sales** to reduce attrition.
- Build the **early-career pipeline** through more junior hiring and training.
- Look into the **gender gap in IT and R&D** through hiring and outreach.


## Repository Structure
```
├── dashboard/      # Power BI file (.pbix)
├── data/           # Dataset (or sample)
├── screenshots/    # Dashboard images
├── report/         # Project report (if shared)
└── README.md
```

## How to Open
1. Download the `.pbix` file from the `dashboard` folder
2. Open it in Power BI Desktop (free from Microsoft)
3. Use the slicers and buttons to explore

## Contact
**Nirmal Shaw**
LinkedIn: www.linkedin.com/in/nirmal-shaw
Portfolio: https://nirmal-shaw.github.io
