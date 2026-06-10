# 📊 HR Analytics Dashboard using Excel, Power Pivot & DAX

## Overview

This project is an interactive **HR Analytics Dashboard** built in **Microsoft Excel** using **Power Pivot, DAX, Data Modeling, Pivot Tables, and Dashboarding techniques**.

The dashboard helps HR teams analyze employee attrition, workforce performance, satisfaction metrics, overtime trends, and department-wise employee insights to support data-driven decision-making.

---

## Project Objectives

* Analyze employee attrition trends.
* Identify departments with high turnover.
* Measure employee satisfaction levels.
* Evaluate performance and tenure metrics.
* Track overtime impact on attrition.
* Create an interactive dashboard for HR stakeholders.

---

## Tools & Technologies

* Microsoft Excel
* Power Pivot
* DAX (Data Analysis Expressions)
* Data Modeling
* Pivot Tables
* Pivot Charts
* Slicers
* Dashboard Design

---

## Data Model

The project follows a **Star Schema Data Model**.

### Fact Table

#### Fact_Attrition

Contains employee attrition and workforce-related records.

Key Attributes:

* Attrition_ID
* Employee_ID
* Date_ID
* Attrition_Status
* Monthly_Income
* OverTime
* YearsAtCompany
* YearsSinceLastPromotion
* JobSatisfaction

---

### Dimension Tables

#### Dim_Employee

Employee demographic information.

* Employee_ID
* Full_Name
* Gender
* Age
* Department
* Job_Role
* Education_Level
* Marital_Status
* Salary
* Experience_Years

#### Dim_Satisfaction

Employee satisfaction metrics.

* Work_Life_Balance
* Job_Involvement
* Environment_Satisfaction
* Relationship_Satisfaction

#### Dim_Performance

Employee performance records.

* Performance_Rating
* Last_Promotion_Year
* Manager_Feedback

#### Dim_Date

Time intelligence table.

* Date
* Month
* Quarter
* Year
* Day_of_Week

---

## Data Modeling

Relationships were created in Power Pivot:

* Dim_Employee → Fact_Attrition
* Dim_Date → Fact_Attrition
* Dim_Performance → Employee Data
* Dim_Satisfaction → Employee Data

This model enables efficient analytical reporting and DAX calculations.

---

## DAX Measures Created

### Attrition Count

```DAX
Attrition_Count =
CALCULATE(
    COUNTROWS(Fact_Attrition),
    Fact_Attrition[Attrition_Status] = "Yes"
)
```

### Attrition Rate

```DAX
Attrition_Rate(%) =
DIVIDE(
    [Attrition_Count],
    COUNTROWS(Fact_Attrition)
) * 100
```

### Average Salary

```DAX
Average_Salary =
AVERAGE(Dim_Employee[Salary])
```

### Overtime Rate

```DAX
Overtime_Rate(%) =
DIVIDE(
    CALCULATE(
        COUNTROWS(Fact_Attrition),
        Fact_Attrition[OverTime] = "Yes"
    ),
    COUNTROWS(Fact_Attrition)
) * 100
```

---

## Dashboard Components

### 1. Attrition by Department

Analyzes employee turnover across departments.

**Insight:** Marketing and Sales departments show higher attrition compared to other departments.

---

### 2. Attrition by Gender

Displays gender-wise attrition distribution.

**Insight:** Male employees account for the highest attrition percentage in the dataset.

---

### 3. Performance & Tenure Analysis

Compares:

* Average Years at Company
* Average Performance Rating

across departments.

---

### 4. Satisfaction Metrics Analysis

Measures:

* Environment Satisfaction
* Work-Life Balance
* Job Involvement

for each department.

---

### 5. Department Rate Metrics

Tracks:

* Attrition Count
* Attrition Rate
* Overtime Rate

to identify workforce risk areas.

---

## Key Insights

* Marketing department recorded the highest attrition.
* Sales department showed elevated overtime percentages.
* Employee satisfaction varied significantly between departments.
* Longer tenure did not always correlate with higher performance.
* Overtime may contribute to employee turnover.

---

## Skills Demonstrated

* HR Analytics
* Data Cleaning
* Data Modeling
* Business Intelligence
* DAX Calculations
* Dashboard Development
* KPI Reporting
* Excel Automation
* Data Visualization

---

## Project Outcomes

This project demonstrates how Excel can be used as a Business Intelligence tool to:

* Build relational data models.
* Create analytical HR dashboards.
* Generate actionable workforce insights.
* Perform advanced KPI analysis using DAX.

---

## Future Improvements

* Power BI Version
* Predictive Attrition Modeling
* Employee Retention Analysis
* Department-Level KPI Scorecards
* Machine Learning Integration
* Automated Data Refresh

---

## Author

### Vishal
