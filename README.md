# Customer Shopping Behavior Analysis

An exploratory analysis of the customer shopping behavior dataset using Python, PostgreSQL, and Power BI.

## Project files

- `customer_shopping_behavior.csv` — source data used by the notebook
- `Customer_Shopping_Behaviour.ipynb` — data cleaning, feature engineering, and PostgreSQL loading
- `customer_behavior_sql_queries.sql` — SQL analyses
- `customer_behavior_dashboard.pbix` — Power BI dashboard
- `Customer Shopping Behavior Analysis (1).pdf` — project report

## Run the notebook

Run the notebook from this directory so its relative CSV path resolves. The notebook expects Python with `pandas`, `sqlalchemy`, and `psycopg2-binary` installed.

The PostgreSQL load cell connects to a local PostgreSQL instance using database `customer_behavior`, user `postgres`, and port `5432`. Set the database password in the environment rather than saving it in the notebook. In PowerShell, for example:

```powershell
$env:POSTGRES_PASSWORD = "your-local-postgres-password"
```

The notebook creates or replaces the `customer` table. Review the connection settings and backup any existing table before running that cell.

## Data notes

- The input contains 3,900 shopping records.
- Missing review ratings are filled using the median rating within each product category.
- Purchase-frequency labels are mapped to approximate day counts; `Bi-Weekly` is interpreted as 14 days and `Every 3 Months` as 90 days.
- The analysis describes this dataset and should not be treated as evidence of causal effects or as a live customer-data feed.
