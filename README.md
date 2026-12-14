# HR Attrition Analytics Dashboard 📊

An interactive **Human Resource Analytics Dashboard** developed using Microsoft Power BI to analyse employee attrition, understand workforce trends, and identify factors affecting employee retention.

---

## 📌 Project Overview

Employee attrition is an important challenge for organisations because it affects workforce stability, productivity, and recruitment costs.

This project uses the IBM HR Analytics Employee Attrition dataset to explore employee information, identify attrition patterns, and present meaningful insights through interactive Power BI dashboards.

The dashboard helps HR teams understand why employees leave and identify areas where employee retention can be improved.

## 🎯 Project Objectives

- Analyse employee attrition and workforce distribution.
- Calculate the overall employee attrition rate.
- Identify departments and job roles with higher attrition.
- Understand the relationship between overtime, job satisfaction, income, and attrition.
- Analyse employee demographics and job-related factors.
- Present HR insights through interactive visualisations.
- Suggest possible strategies to improve employee retention.

---

## 🖥️ Dashboard Preview

### 1. HR Executive Overview

Provides a summary of the organisation's workforce, including total employees, active employees, attrition count, and attrition rate.

![HR Executive Overview](dashboard-overview.png)

### 2. Attrition Analysis

Explores employee attrition across departments, job roles, demographics, and other employee-related factors.

![Attrition Analysis](attrition_analysis.png)

### 3. Retention Levers

Highlights factors associated with employee attrition, helping identify areas that may require attention to improve retention.

![Retention Levers](retention-levers.png)

### 4. Employee Details

Provides a detailed view of employee information to support further HR analysis.

![Employee Details](employee-details.png)

---

## 📂 Dataset Information

**Dataset:** IBM HR Analytics Employee Attrition Dataset

The dataset contains employee-related information used to analyse workforce patterns and employee attrition.

| Dataset Information | Details |
|---|---|
| Dataset Name | IBM HR Analytics Employee Attrition |
| Total Records | 1,470 employees |
| Original Columns | 35 |
| File Format | Excel (.xlsx) |
| Target Variable | Attrition |
| Analysis Tool | Microsoft Power BI |

The dataset includes information such as:

- Age
- Gender
- Department
- Job Role
- Monthly Income
- Job Satisfaction
- Years at Company
- OverTime
- Attrition Status

---

## 🛠️ Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and data visualisation |
| Power Query Editor | Data cleaning and transformation |
| DAX | Creating calculated measures |
| Microsoft Excel | Dataset storage and initial inspection |
| IBM HR Analytics Dataset | Source of employee data |

---

## ⚙️ Project Methodology

### 1. Data Collection

The IBM HR Analytics Employee Attrition dataset was collected in Excel format and imported into Power BI.

### 2. Data Cleaning

Power Query Editor was used to inspect and prepare the dataset for analysis.

The process included:
- Checking column names and data types.
- Inspecting missing and duplicate values.
- Preparing the dataset for analysis.
- Ensuring consistent data formats.

### 3. Data Transformation

Additional categories were created to make the analysis easier and more meaningful.

Examples include:
- Age Group
- Tenure Group
- Income Group
- Job Level Category

### 4. Data Modelling

The prepared data was organised for analysis and used to create relationships and measures required for the dashboard.

### 5. DAX Measures

DAX (Data Analysis Expressions) was used to calculate important HR metrics.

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
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)
```

### 6. Dashboard Development

Interactive dashboards were created to present workforce information, attrition trends, employee details, and retention-related insights.

---

## 📈 Key Findings and Insights

The analysis highlighted the following findings:

1. **Overall Attrition:** Approximately 16.1% attrition was observed, representing 237 employees who left the organisation.

2. **Overtime:** Employees working overtime showed a higher attrition rate of approximately 30.5%, compared with approximately 10% among employees not working overtime.

3. **Department Analysis:** Research and Development showed notable attrition patterns.

4. **Job Role Analysis:** Laboratory Technicians working overtime were identified as an area of concern.

5. **Stock Options:** Employees without stock options showed higher attrition patterns.

6. **Income and Job Satisfaction:** Lower income and lower job satisfaction were associated with higher attrition patterns.

7. **Employee Retention:** 97 active employees were flagged as potentially at risk based on overtime and low job satisfaction indicators.

*These findings represent patterns in the available dataset and do not establish that any single factor directly causes employee attrition.*

---

## 💡 Recommendations

Based on the analysis, the following recommendations can be considered:

- Review overtime distribution and workload management.
- Improve employee engagement and job satisfaction.
- Review compensation and employee benefits.
- Pay attention to departments and job roles showing higher attrition.
- Introduce employee feedback and retention initiatives.
- Monitor employee satisfaction and workforce trends regularly.

---

## 📁 Project Files

| File Name | Description |
|---|---|
| `bi_assignment.pbix` | Power BI dashboard project file |
| `BUSINESS_INTELLIGENCE_PROJECT.pdf` | Detailed project documentation |
| `IBM HR Analytics dataset.xlsx` | Dataset used for analysis |
| `README.md` | Project overview and documentation |
| `dashboard-overview.png` | Executive overview screenshot |
| `attrition_analysis.png` | Attrition analysis screenshot |
| `retention-levers.png` | Retention analysis screenshot |
| `employee-details.png` | Employee details screenshot |

---

## ▶️ How to View the Project

1. Open or download the `bi_assignment.pbix` file from this repository.
2. Open it using Microsoft Power BI Desktop.
3. Explore the dashboard pages.
4. Use the available filters and visualisations to analyse employee attrition.

**Note:** Microsoft Power BI Desktop is required to open and interact with the `.pbix` file.

---

## 📚 Learning Outcomes

Through this project, we gained practical experience in:

- Working with real-world HR datasets.
- Data cleaning and transformation using Power Query.
- Creating calculated measures using DAX.
- Designing interactive Power BI dashboards.
- Analysing employee attrition patterns.
- Converting raw data into meaningful business insights.
- Presenting data-driven recommendations.

---

## 👩‍💻 Contributors

- **Iccha Yadav**

**Course:** M.Sc. Computer Science  
**Project:** Business Intelligence – HR Attrition Analytics Dashboard

---

## ⭐ Conclusion

The HR Attrition Analytics Dashboard demonstrates how Business Intelligence tools can transform employee data into meaningful insights.

By analysing employee demographics, job roles, overtime, income, and job satisfaction, the project helps identify attrition patterns and areas where organisations can focus their employee retention efforts.

The project provided practical experience in data analysis, data visualisation, Power BI, Power Query, and DAX.
