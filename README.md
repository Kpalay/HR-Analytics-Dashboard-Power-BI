# HR Analytics Dashboard (Power BI)
## Project Overview
This project analyzes employee attrition for a workforce of 7,000 people using Power BI.
The dashboard tracks headcount, attrition rate, average age and performance rating,
and breaks attrition down by age, department, job role and year hired.
It also shows how the workforce and total annual salary are distributed across age groups and gender.

**Goal:** Help HR teams see where employees leave and how the workforce is made up,
using interactive filters for education, gender, marital status and employment type.

**Data:** AI-generated (synthetic) dataset, created for learning and portfolio purposes.

## Dashboard Preview
![HR Analytics Dashboard](images/hr_dashboard_overview.png)
## Business Questions
- What is the overall attrition rate?
- Which departments, job roles and age groups lose the most employees?
- How is the workforce distributed by age and gender?
- How does total annual salary vary by age group?
  
## Key Metrics
| Metric | Value |
| Total Employees | 7,000 |
| Total Attrition | 2,007 |
| Attrition Rate | 28.67% |
| Active Employees | 4,993 |
| Average Age | 34 |
| Projects Completed | 21,001 |
| Avg Performance Rating | 3.35 |

## Dashboard Features
- **Slicers:** Education, Gender, Marital Status, Employment Type, plus a Clear All button
- **Visuals:** Employees by Age Group & Gender, Attrition by Age, Attrition by Department,
- Attrition by Year Hired, Annual Salary by Age Group, Attrition Rate by Job Role

## Key Insights
- Attrition is high (28.67%) and spread widely, not driven by one segment.
- All ten departments lose between 177 and 219 employees. Customer Service (219) and Administration (217) are highest.
- Attrition rates by job role range from 26.50% (Executive) to 30.35% (Manager).
- Attrition peaks in the early 30s, with another spike among the youngest employees.
- Ages 26-35 are the largest group and account for the highest total annual salary.
- Attrition by hire year is steady, around 153-191 per year. 2026 is lower because it is a partial year.

## Tools and Skills
Power BI Desktop · DAX · Power Query · Excel/CSV · Data Modeling · Data Visualization

## Dataset
This project uses an AI-generated (synthetic) HR dataset created for learning and portfolio purposes. 
It does not contain real employee data. The dataset covers 7,000 employees and includes fields such as age,
gender, education, marital status, employment type, department, job role, hire year, attrition status, annual salary and performance rating.

## Project Structure
dashboard/   Power BI file (.pbix)
data/        Dataset
images/      Dashboard screenshots

## How to Use
1. Download `dashboard/hr_analytics_dashboard.pbix`.
2. Open it in Power BI Desktop (free).
3. Use the slicers to filter, and click **Clear all slicers** to reset.

## Author
Joseph S. Kpalay
