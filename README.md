# HR Attrition Analytics Dashboard 📊

<p align="center">
  <b>HR Attrition & Headcount Analysis using Microsoft Power BI</b>
</p>

<p align="center">
  An interactive Business Intelligence project to analyze employee attrition, workforce trends and HR insights.
</p>

---

## 📌 Project Overview

The **HR Attrition Analytics Dashboard** is a Business Intelligence project developed using Microsoft Power BI.

The project analyzes employee data to understand attrition patterns, identify factors associated with employee turnover and present meaningful insights through interactive dashboards.

The dashboard helps HR teams understand workforce trends, identify potential retention issues and make data-driven decisions.

## 🎯 Project Objectives

- Analyze employee attrition patterns.
- Understand workforce trends and employee distribution.
- Identify factors associated with employee turnover.
- Analyze the relationship between overtime, income, satisfaction and attrition.
- Present HR insights through interactive visualizations.
- Support better employee retention and HR decision-making.

---

## 🖥️ Dashboard Preview

![HR Executive Overview](dashboard-overview.png)

## 📊 Dashboard Pages

### 1. HR Executive Overview

Provides an overall picture of the workforce through key performance indicators, employee attrition metrics and department-wise analysis.

![HR Executive Overview](dashboard-overview.png)

### 2. Attrition Deep Dive

Explores employee attrition patterns and factors associated with employees leaving the organization.

![Attrition Deep Dive](attrition_analysis.png)

### 3. Retention Levers

Highlights factors that HR can investigate to improve employee retention, including overtime, stock options and job satisfaction.

![Retention Levers](retention-levers.png)

### 4. Employee Details

Provides detailed employee-level information through a drill-through report page.

![Employee Details](employee-details.png)

---

## 📂 Dataset Information

**Dataset:** IBM HR Analytics Employee Attrition

| Description | Details |
|---|---|
| Total Employee Records | 1,470 |
| Original Columns | 35 |
| Dataset Format | Excel / CSV source data |
| Domain | Human Resources |
| Tool | Microsoft Power BI |

The dataset contains employee information such as:

- Age
- Department
- Job Role
- Monthly Income
- Job Satisfaction
- Work-Life Balance
- Overtime
- Years at Company
- Stock Option Level
- Attrition Status

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** – Dashboard development and visualization.
- **Power Query Editor** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – Calculations and measures.
- **Microsoft Excel** – Dataset storage and handling.
- **IBM HR Analytics Dataset** – Employee attrition data.

---

## ⚙️ Project Methodology

### 1. Data Acquisition
Downloaded and imported the IBM HR Analytics Employee Attrition dataset into Power BI.

### 2. Data Cleaning
Used Power Query Editor to:
- Check column quality and data distribution.
- Check for duplicate employee records.
- Remove unnecessary columns.
- Rename the data table to HR DATA.

### 3. Data Transformation
Created four conditional columns:
- Age Group
- Tenure Group
- Income Group
- Job Level Category

### 4. Data Modeling
Checked the data types and model structure. The project uses one flat employee table, so additional relationships were not required.

### 5. DAX Measures
Created measures to calculate important HR metrics.

Examples:

**Total Employees**
```dax
Total Employees = COUNTROWS('HR DATA')
```

**Attrition Count**
```dax
Attrition Count =
CALCULATE(
    COUNTROWS('HR DATA'),
    'HR DATA'[Attrition] = "Yes"
)
```

**Active Employees**
```dax
Active Employees =
CALCULATE(
    COUNTROWS('HR DATA'),
    'HR DATA'[Attrition] = "No"
)
```

**Attrition Rate**
```dax
Attrition Rate =
DIVIDE([Attrition Count], [Total Employees], 0)
```

### 6. Dashboard Development
Created four interactive report pages using cards, charts, slicers, Key Influencers, Decomposition Tree and drill-through functionality.

---

## 📈 Key Project Insights

- Overall employee attrition rate is approximately **16.1%**.
- A total of 237 employees have left the organization.
- Employees working overtime show an attrition rate of approximately **30.5%**, compared with about 10% for employees not working overtime.
- Research & Development has notable attrition, particularly among Laboratory Technicians working overtime.
- Employees with no stock options show higher attrition in the analysis.
- Lower income and job satisfaction are associated with higher attrition.
- The analysis identified **97 active employees** with high-risk signals based on overtime and low job satisfaction.

---

## 💡 Recommendations

1. Review overtime distribution and workload management.
2. Investigate retention challenges in the Research & Development department.
3. Review employee benefits and stock option opportunities.
4. Monitor job satisfaction and employee feedback.
5. Identify employees who may need additional HR support.

---

## 📁 Project Files

| File Name | Description |
|---|---|
| `bi_assignment.pbix` | Interactive Power BI dashboard |
| `IBM HR Analytics dataset.xlsx` | Employee analytics dataset |
| `BUSINESS_INTELLIGENCE_PROJECT.pdf` | Complete project documentation |
| `dashboard-overview.png` | Executive overview screenshot |
| `attrition_analysis.png` | Attrition deep dive screenshot |
| `retention-levers.png` | Retention analysis screenshot |
| `employee-details.png` | Employee details screenshot |

---

## 🚀 How to View the Project

1. Download the `bi_assignment.pbix` file from this repository.
2. Open the file using Microsoft Power BI Desktop.
3. If Power BI requests the source dataset, download `IBM HR Analytics dataset.xlsx` and reconnect the data source if necessary.
4. Explore the four dashboard pages.
5. Use the available filters and interactive visualizations to analyze employee attrition.

---

## ⚠️ Dataset Limitations

- The dataset does not contain a hire-date field, so a true time-series or rolling headcount trend cannot be created.
- Attrition is recorded as Yes/No, without a voluntary versus involuntary distinction.
- The analysis is based on the available dataset and its recorded employee attributes.

---

## 📚 Challenges & Learning

Through this project, we gained practical experience in:

- Data cleaning and transformation using Power Query.
- Creating calculated measures using DAX.
- Designing interactive dashboards in Power BI.
- Using Key Influencers and Decomposition Tree visuals.
- Implementing drill-through functionality.
- Understanding employee attrition patterns through data analysis.

---

## 👩‍💻 Project Contributors

**Iccha Yadav**

**Project:** HR Attrition and Headcount Dashboard  
**Domain:** Business Intelligence  
**Tool:** Microsoft Power BI Desktop

---

<p align="center">
  <b>Thank you for visiting my project! ⭐</b>
</p>
