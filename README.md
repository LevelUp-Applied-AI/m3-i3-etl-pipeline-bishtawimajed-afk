[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/Nvxy3054)
# ETL Pipeline — Amman Digital Market

## Overview
This pipeline automates the extraction of sales data from the Amman Digital Market database, transforms it into meaningful customer insights, and loads the results into both a new database table and a CSV file.

<!-- What does this pipeline do? -->

## Setup

1. Start PostgreSQL container:
   ```bash
   docker run -d --name postgres-m3-int \
     -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres \
     -e POSTGRES_DB=amman_market \
     -p 5432:5432 -v pgdata_m3_int:/var/lib/postgresql/data \
     postgres:15-alpine
   ```
2. Load schema and data:
   ```bash
   psql -h localhost -U postgres -d amman_market -f schema.sql
   psql -h localhost -U postgres -d amman_market -f seed_data.sql
   ```
3. Install dependencies: `pip install -r requirements.txt`

## How to Run

```bash
python etl_pipeline.py
```

## Output
The customer_analytics.csv file contains a summary of each customer's activity, including:

Total Revenue: Sum of all non-cancelled orders.

Total Orders: Count of unique orders placed.

Average Order Value: Revenue divided by orders.

Top Category: The product category where the customer spent the most.
<!-- What does customer_analytics.csv contain? -->

## Quality Checks
The pipeline performs the following validations to ensure data integrity:

No Nulls: Ensures customer_id and names are present.

Revenue > 0: Confirms that only positive sales are recorded.

Unique IDs: Checks that each customer appears only once in the final report.

<!-- What validations are performed and why? -->

---

## License

This repository is provided for educational use only. See [LICENSE](LICENSE) for terms.

You may clone and modify this repository for personal learning and practice, and reference code you wrote here in your professional portfolio. Redistribution outside this course is not permitted.
