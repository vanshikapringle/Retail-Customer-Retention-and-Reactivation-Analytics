Retail Customer Retention and Reactivation Analytics
<div align="center">
  <p><strong>From grocery baskets to household retention insights.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black" alt="Google Colab" />
    <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB" />
    <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge" alt="Power BI" />
  </p>
</div>📖 Overview
This project analyzes 2,595,732 grocery transaction line items from dunnhumby's The Complete Journey dataset. It tracks which households stop shopping for at least 30 days, which return after a lapse, and how shopping activity varies across first-observed purchase cohorts.

The analysis runs in Google Colab using Pandas and DuckDB SQL. Power BI visualizes the results with trend charts, DAX KPI cards, and a cohort retention heatmap.
📊 Dashboard

Metric	Definition
Lapse rate	Households that were active at the previous checkpoint and are now lapsed, divided by all previously active households.
Reactivation rate	Households that were lapsed at the previous checkpoint and are now active, divided by all previously lapsed households.
Cohort retention	Active households at a given period since their first observed shopping period, divided by the original cohort size. Returning households can count as active again.


A household is lapsed when its last observed purchase was at least 30 days before the checkpoint. Checkpoints occur every 30 days. Rates are blank when the eligible group is empty, and future cohort periods are blank.
🔍 Key Findings
- 10.36% lapse rate at day 690. Of 2,037 previously active households, 211 became lapsed.
- 43.07% reactivation rate at day 690. Of 462 previously lapsed households, 199 were active again.
- 81.10% one-period retention for the day 30 cohort. One period after their first observed shopping period, 429 of 529 households were active.
🛠 Tech Stack
Tool	Role
Python and Pandas	Load and inspect the transaction data, validate a sample basket, and export summary CSVs.
DuckDB SQL	Aggregate product lines into baskets, measure gaps between visits, and build household snapshots and cohort summaries.
Power BI and DAX	Visualize lapse and reactivation trends, calculate latest-checkpoint KPIs, and display retention by cohort.
Google Colab	Run and document the analysis notebook.


⚙️ Analysis Workflow
1. Validate the transaction grain. Inspect a sample basket and compare its product count and sales total in Pandas and SQL.
2. Build shopping histories. Aggregate product lines into baskets and use LAG() to calculate gaps between distinct shopping days for each household.
3. Create household snapshots. At each 30-day checkpoint, look back to the most recent purchase. Households remain in the snapshot even during periods when they buy nothing.
4. Calculate transitions and retention. Compare consecutive statuses, calculate rates with their eligible populations, and group households by first observed shopping period.
5. Verify the dashboard. Cross-check the Power BI charts, KPI cards, and cohort figures against SQL outputs.
🚀 Run the Analysis
1. Download The Complete Journey from the dunnhumby Source Files page and extract transaction_data.csv.
2. Upload the CSV to your Google Drive and open [the analysis notebook](./notebooks/retail_retention_analysis.ipynb) in Colab.
3. Mount Drive, update csv_path to point to your copy, and run the notebook from top to bottom.
4. Download retail_period_metrics.csv and retail_cohort_retention.csv from Colab. Import them into Power BI Desktop to build the visuals or update the source paths in the saved report if a PBIX is included.
📝 Scope
The analysis measures observed purchase inactivity and returns between checkpoints. First-observed cohorts reflect when households first appear in the dataset. Interpret rates from small cohorts alongside their household counts.
<div align="center">
  <sub>Built by Vanshika Pringle</sub>
</div>
