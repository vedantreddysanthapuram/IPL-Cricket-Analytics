
# IPL Cricket Analytics

## Project Overview
This project analyses IPL cricket match data using Databricks, PySpark, Spark SQL and Delta Lake.

The main objective is to explore match results, compare team performance and understand IPL season-wise match statistics through data analysis and visualisation.

## Dataset Information
- Dataset: IPL Matches
- Total records: 1,095 matches
- Total columns: 20

## Technologies Used
- Databricks
- PySpark
- Spark SQL
- Delta Lake
- Databricks AI/BI Dashboards

## Project Workflow

1. Uploaded the IPL matches CSV file into Databricks.
2. Loaded the raw data using PySpark.
3. Explored the dataset structure and column types.
4. Checked missing values, empty text values and duplicate records.
5. Created a cleaned Delta table.
6. Used SQL queries to analyse team match wins and matches by season.
7. Created visualisations and an interactive IPL season filter.
8. Published the IPL Cricket Performance Dashboard.

## Data Quality Results
- Missing values: 0
- Empty text values: 0
- Duplicate match ID records: 0
- Completely duplicated rows: 0

## Key Analysis
- Team-wise match wins
- Number of matches played in each IPL season
- Toss decision analysis

## Dashboard
**IPL Cricket Performance Dashboard**

[Open IPL Cricket Performance Dashboard](https://dbc-67ce651f-b616.cloud.databricks.com/dashboardsv3/01f1f122bb1710f3a8df9bcd2ef129c9/published?o=7474658990879225)

## Project Files
- IPL_Cricket_Analytics.ipynb – Jupyter Notebook
- IPL_Cricket_Analytics.html – HTML export of the notebook
- README.md – Project documentation

## Conclusion
This project demonstrates how PySpark and SQL can be used to explore and analyse IPL cricket data. The interactive dashboard makes it easier to understand team performance and season-wise match statistics.
