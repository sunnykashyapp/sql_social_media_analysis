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
| **Size** | 300 rows, 66 columns, one row per participant |
| **Nature of data** | Synthetic (AI-generated). Every row is flagged `synthetic_flag = 1` in the dataset. |

The CSV is in the `csv_file` folder.

---

## Project Structure

```
├── csv_file/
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

Instead of typing out checks for 66 columns by hand, I wrote queries on `information_schema.columns` that generate each check for every column automatically.

**Result:** No duplicate participant IDs, extra spaces or text case problems. Missing values were found only in `secondary_platform` (3 rows) and `severity_stage` (89 rows). I left the data unchanged.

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

1. **Usage quartiles:** The highest-usage quartile (about 6.8 hours a day) averaged 8.1 on the dopamine dysregulation index, against 1.2 for the lowest quartile (about 1.6 hours a day). Productivity self-rating fell from 9.2 to 3.7.
2. **Correlation:** Daily hours and dopamine dysregulation had a correlation of about 0.99. This is unusually strong, which is expected for synthetic data.
3. **Platforms and age:** TikTok users had the highest average dysregulation (8.3), against 5.6 for Instagram and 5.4 for YouTube. The 13-17 age group scored highest (9.0).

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

- The data is synthetic (AI-generated), so the findings show patterns in this dataset and do not describe real people.
- Correlation does not mean that usage causes dysregulation.

---

## About Me

**Sunny Kashyap** | [LinkedIn](https://www.linkedin.com/in/sunnykashyap1111) | [GitHub](https://github.com/sunnykashyapp)
