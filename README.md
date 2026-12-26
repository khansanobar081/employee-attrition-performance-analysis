# Employee Attrition and Performance Analysis

**TCS Industry Internship Project | HR Analytics | Microsoft Power BI**

## Project Overview
This project analyses employee attrition (employees leaving an organisation) using an interactive Power BI dashboard. It examines how attrition differs across departments and demographic groups, and shows monthly income against performance rating.

## Objectives
- Clean and prepare employee data
- Create key HR measures using DAX
- Compare attrition by department, gender, age group and marital status
- Explore monthly income versus performance rating
- Present findings through an interactive dashboard

## Tools Used
- Microsoft Power BI Desktop
- Power Query (data cleaning)
- DAX (calculations)

## Dataset
[IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) (Kaggle)

- 1,470 employee records and 35 columns
- Fictional data created by IBM data scientists
- The raw CSV is not uploaded separately; the `.pbix` file contains an imported copy of the data.
- License: [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) (database) and [Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/) (contents).

## Key Metrics
| Metric | Value |
|---|---|
| Total Employees | 1,470 |
| Attrition Count | 237 |
| Attrition Rate | 16.12% |
| Average Salary (mean monthly income; currency not specified) | 6,503 |
| Average Tenure | 7.01 years |
| Average Years Since Last Promotion | 2.19 years |

## Dashboard Pages
1. **Overview:** KPI cards, department charts and a department slicer
2. **Demographics:** attrition count and attrition rate by gender, age group and marital status
3. **Performance:** scatter chart of monthly income versus performance rating
4. **Employee Details:** employee-level table with department drill-through
## Dashboard Preview

### 1. Overview
![Overview dashboard](Screenshots/01_Overview.png)

### 2. Demographics
![Demographics dashboard](Screenshots/02_Demographics.png)

### 3. Performance
![Performance dashboard](Screenshots/03_Performance.png)

### 4. Employee Details
![Employee details page](Screenshots/04_Employee_Details.png)

## Key Findings
- Sales has the highest department attrition rate (20.63%).
- The 18–25 age group has the highest attrition rate (35.77%).
- The 26–35 age group has the highest number of leavers (116).
- Single employees have the highest attrition rate by marital status (25.53%).
- Male attrition is 17.01%, compared with 14.80% for female employees.

These findings are descriptive. They show differences between groups, not the causes of attrition.

## Data Preparation
- Checked all 35 columns for errors, empty values and data types
- Confirmed that employee numbers are unique
- Created an `AgeGroup` column (18–25, 26–35, 36–45, 46–55, 56+)

## Limitations
- The dataset has no date column, so trends over time and annual turnover are not analysed.
- Performance rating contains only two values (3 and 4), which limits performance comparison.

## Author
**Sanobar**
Third Year B.Sc. Information Technology

## Project Demo Video

A demonstration of the Employee Attrition and Performance Analysis Power BI dashboard.

[Watch Project Demo Video](https://drive.google.com/file/d/1bS6f5hX3bSjkyLRrCNl1U1TyfxTHJjNw/view?usp=sharing)
