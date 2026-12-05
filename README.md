# HR Analytics: Employee Attrition Analysis and Prediction

Capstone project (Data Analysis with Power BI and KNIME), MCA, K.R. Mangalam University.

**Team Air:** Keshav Kamboj, Pawan Kumar, Pankaj

## Dashboard

![Power BI dashboard](screenshots/PowerBI_3_Dashboard_Overview.png)

## KNIME Workflow

![KNIME workflow](screenshots/KNIME_1_Complete_Workflow.png)

## Key Findings

- 237 of 1,470 employees left (attrition rate 16.1%).
- The 18-25 age group has the highest attrition rate (about 35.8%).
- About 31% of employees with overtime left, against about 10% without.
- About 21.8% left in the "up to 5k" salary group, against about 3.8% in 15k+.

## Model (Decision Tree, 70:30 split)

| Accuracy | Precision | Recall |
|---|---|---|
| 85.03% | 72.73% | 11.27% |

Recall is low, so the model misses many employees who actually leave. k-Means (3 clusters) was also used to group employees.

## Files

| File | Description |
|---|---|
| `HR_Analytics.csv` | Dataset (1,480 rows before cleaning) |
| `HR_Analytics_Dashboard.pbix` | Power BI dashboard |
| `HR_ANALYST_KNIME_project.knwf` | KNIME workflow |
| `HR_Analytics_Report_Team_Air.pdf` | Project report |
| `screenshots/` | Power BI and KNIME screenshots |

## How to Run

1. **Power BI:** open the `.pbix` file in Power BI Desktop.
2. **KNIME:** use *File > Import KNIME Workflow* and select the `.knwf` file.
3. In the **CSV Reader** node (inside KNIME), select `HR_Analytics.csv` from your computer.
4. In the **CSV Writer** node, set your own output path for `HR_Clean.csv`, then execute the workflow.
