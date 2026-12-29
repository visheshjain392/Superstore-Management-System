# Superstore Management System — Exploratory Data Analysis and Power BI Portfolio

This learning project explores a fictional retail-order dataset with Python (Pandas, NumPy, Matplotlib, Seaborn) and includes a Power BI dashboard artifact. The data generator uses Faker and randomized values. These are not real customer, business, income, or accounting records.

## Project files

- [Synthetic data generator](data_generator.py)
- [Order dataset](Superstore_Management_System.csv)
- [Exploratory analysis notebook](EDA_Superstore.ipynb)
- [Stored analysis summary](eda_analysis_summary.csv)
- [Power BI project](EDA%20Project.pbix)

## Data-quality and reconciliation note (30 December 2026)

The current CSV (blob `ca6c620b24b6818d8038c92464eeceaf19b8eb68`) contains 1,000 unique order IDs. A direct row-level, cent-precision reconciliation against the stored summary (blob `8eb36b8140f5a47eb146709be3e34ab03e5d9350`) gives:

| Metric | Stored summary | Current CSV | CSV minus summary |
|---|---:|---:|---:|
| Orders | 1,000 | 1,000 | 0 |
| Modeled sales amount | 12,530,312.90 | 12,692,762.55 | 162,449.65 |
| Modeled profit | 3,085,010.78 | 3,179,266.20 | 94,255.42 |

The discrepancy is confirmed; its cause and the current Power BI refresh have not been verified. The dataset does not specify a currency. Of the 1,000 records, 239 are marked Delivered, and 761 are Returned, Pending, or Cancelled. Their modeled amounts depend on status and should not be interpreted as realized revenue, payment, or accounting profit. All current rows have positive modeled profit; this dataset does not substantiate loss-making segment claims. Customer and product IDs also require stable identity validation before repeat-customer or product-level analysis.

The notebook, summary, generator, dataset and PBIX are preserved as learning artifacts. Before using the analysis as a reporting template, reconcile the source and report, establish order-status and identity rules, and refresh and independently validate the dashboard in an authorized Power BI environment.
