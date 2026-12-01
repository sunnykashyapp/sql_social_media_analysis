# Social Media Usage, Dopamine & Productivity Analysis

A SQL project that audits the quality of a social media behaviour dataset, remodels it into a star schema, and analyses how daily social media use relates to dopamine dysregulation, productivity, sleep and addiction risk.

**Tools:** MySQL, MySQL Workbench

---

## Questions This Project Answers

1. Do people who use social media more have higher dopamine dysregulation and lower productivity?
2. How strong is the relationship between daily usage hours and dysregulation?
3. Which platforms, age groups and employment groups show the highest risk?
4. How many participants fall into each addiction risk level?

---

## Dataset

| | |
|---|---|
| **Source** | [dataset name and link] |
| **Size** | [N] rows, about 60 columns, one row per participant |
| **Nature of data** | [Synthetic / survey-style. Write the truth here.] |


---

## Project Structure

```
├── 01_data_quality_checks.sql
├── 02_star_schema.sql
└── 03_analysis.sql
```

---

## What I Did

### 1. Data Quality Checks (`01_data_quality_checks.sql`)

Checked the raw table for:

- Null values
- Duplicate participant IDs
- Extra spaces
- Inconsistent text case
- Out-of-range values
- Distinct values per column

Instead of typing out checks for about 60 columns by hand, I wrote queries on `information_schema.columns` that generate each check for every column automatically.

**Result:** [Write what you found, e.g. "No nulls or duplicates found" or "X rows had problems, fixed by ..."]

### 2. Star Schema (`02_star_schema.sql`)

Split the single flat table into three tables and loaded them using `INSERT ... SELECT` with joins.

| Table | Type | Contents |
|---|---|---|
| `dim_participant` | Dimension | Age, gender, education level, employment status |
| `dim_platform` | Dimension | Primary platform |
| `fact_social_media_behavior` | Fact | Usage, sleep, focus, productivity and risk measures |

The fact table links to both dimension tables through foreign keys.

### 3. Analysis (`03_analysis.sql`)

Twelve queries using:

- CTEs and subqueries
- Window functions: `NTILE`, `RANK`, `DENSE_RANK`, `ROW_NUMBER`
- `GROUP BY` with `HAVING`
- `CASE` bucketing
- Joins across the fact and dimension tables
- A correlation coefficient calculated directly in SQL

---

## Key Findings

1. **Usage quartiles:** [e.g. "The highest-usage quartile averaged X dysregulation vs Y for the lowest."]
2. **Correlation:** [e.g. "Correlation between daily hours and dysregulation was X."]
3. **Risk and platforms:** [e.g. risk level counts, or the platform with the highest average dysregulation.]

---

## SQL Skills Used

Joins, CTEs, window functions, subqueries, `GROUP BY` / `HAVING`, `CASE`, conditional aggregation, `information_schema`, star schema design.

---

## How to Run

1. Import the raw CSV into MySQL as `social_media_dopamine_productivity` (database: `social_media_analytics`).
2. Run `01_data_quality_checks.sql`.
3. Run `02_star_schema.sql`.
4. Run `03_analysis.sql`.

---

## Limitations

- The data is [synthetic / self-reported], so the findings show patterns in this dataset and do not prove cause and effect.
- Correlation does not mean that usage causes dysregulation.

---

## About Me

**Sunny Kashyap** |
